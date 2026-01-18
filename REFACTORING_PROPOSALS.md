# Propostas de Refatoração - TelegramSimpleMessenger

Este documento apresenta implementações concretas para corrigir os problemas identificados na análise de design.

---

## 🔴 REFATORAÇÕES CRÍTICAS

### 1. Padronizar Tratamento de Erros com Result Object Pattern

#### ❌ Código Atual (Inconsistente)
```ruby
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id)
  return "API key and chat ID are required" unless api_key && chat_id  # ❌ String

  response = HTTParty.post(...)

  raise Error, "Failed to send message: #{response.body}" unless response.success?  # ❌ Exception

  response  # ❌ HTTParty object
end
```

#### ✅ Proposta 1: Result Object Pattern

**Criar classe Result:**
```ruby
# lib/telegram_simple_messenger/result.rb
module TelegramSimpleMessenger
  class Result
    attr_reader :response, :error_message, :error_type

    def initialize(success:, response: nil, error_message: nil, error_type: nil)
      @success = success
      @response = response
      @error_message = error_message
      @error_type = error_type
    end

    def success?
      @success
    end

    def failure?
      !@success
    end

    def message_id
      return nil unless success?
      response.dig("result", "message_id")
    end

    def data
      return nil unless success?
      response["result"]
    end
  end
end
```

**Refatorar send_message:**
```ruby
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id)
  # Validações
  return Result.new(
    success: false,
    error_message: "Message cannot be nil or empty",
    error_type: :validation_error
  ) if message.nil? || message.to_s.strip.empty?

  return Result.new(
    success: false,
    error_message: "API key and chat ID are required",
    error_type: :configuration_error
  ) unless api_key && chat_id

  # Enviar mensagem
  begin
    response = HTTParty.post(
      "https://api.telegram.org/bot#{api_key}/sendMessage",
      body: { chat_id: chat_id, text: message },
      timeout: 10
    )

    if response.success?
      Result.new(success: true, response: response.parsed_response)
    else
      Result.new(
        success: false,
        error_message: "Telegram API error: #{response.code} - #{response.body}",
        error_type: :api_error
      )
    end
  rescue Net::OpenTimeout, Net::ReadTimeout => e
    Result.new(
      success: false,
      error_message: "Request timeout: #{e.message}",
      error_type: :timeout_error
    )
  rescue StandardError => e
    Result.new(
      success: false,
      error_message: "Unexpected error: #{e.message}",
      error_type: :unknown_error
    )
  end
end
```

**Uso:**
```ruby
result = TelegramSimpleMessenger.send_message("Hello World!")

if result.success?
  puts "✅ Mensagem enviada! ID: #{result.message_id}"
else
  puts "❌ Falha: #{result.error_message} (#{result.error_type})"
end
```

#### ✅ Proposta 2: Bang Methods (send_message!)

```ruby
# Método seguro que retorna Result
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id)
  # ... retorna Result object
end

# Método bang que lança exceções
def self.send_message!(message, api_key = default_api_key, chat_id = default_chat_id)
  result = send_message(message, api_key, chat_id)

  unless result.success?
    case result.error_type
    when :validation_error
      raise ValidationError, result.error_message
    when :configuration_error
      raise ConfigurationError, result.error_message
    when :timeout_error
      raise TimeoutError, result.error_message
    when :api_error
      raise ApiError, result.error_message
    else
      raise Error, result.error_message
    end
  end

  result
end
```

**Definir exceções customizadas:**
```ruby
module TelegramSimpleMessenger
  class Error < StandardError; end
  class ValidationError < Error; end
  class ConfigurationError < Error; end
  class TimeoutError < Error; end
  class ApiError < Error; end
end
```

---

### 2. Implementar Validações Robustas

```ruby
# lib/telegram_simple_messenger/validators.rb
module TelegramSimpleMessenger
  module Validators
    MAX_MESSAGE_LENGTH = 4096  # Limite do Telegram

    def self.validate_message(message)
      return { valid: false, error: "Message cannot be nil" } if message.nil?

      message_str = message.to_s.strip

      return { valid: false, error: "Message cannot be empty" } if message_str.empty?

      if message_str.length > MAX_MESSAGE_LENGTH
        return {
          valid: false,
          error: "Message too long (#{message_str.length}/#{MAX_MESSAGE_LENGTH} characters)"
        }
      end

      { valid: true }
    end

    def self.validate_api_key(api_key)
      return { valid: false, error: "API key cannot be nil" } if api_key.nil?

      api_key_str = api_key.to_s.strip

      return { valid: false, error: "API key cannot be empty" } if api_key_str.empty?

      # Formato básico: 123456789:ABC-DEF...
      unless api_key_str.match?(/^\d+:[A-Za-z0-9_-]+$/)
        return { valid: false, error: "API key format is invalid" }
      end

      { valid: true }
    end

    def self.validate_chat_id(chat_id)
      return { valid: false, error: "Chat ID cannot be nil" } if chat_id.nil?

      chat_id_str = chat_id.to_s.strip

      return { valid: false, error: "Chat ID cannot be empty" } if chat_id_str.empty?

      # Pode ser número ou @username
      unless chat_id_str.match?(/^(-?\d+|@\w+)$/)
        return { valid: false, error: "Chat ID format is invalid" }
      end

      { valid: true }
    end
  end
end
```

**Uso no send_message:**
```ruby
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id)
  # Validar mensagem
  validation = Validators.validate_message(message)
  return Result.new(success: false, error_message: validation[:error], error_type: :validation_error) unless validation[:valid]

  # Validar API key
  validation = Validators.validate_api_key(api_key)
  return Result.new(success: false, error_message: validation[:error], error_type: :validation_error) unless validation[:valid]

  # Validar Chat ID
  validation = Validators.validate_chat_id(chat_id)
  return Result.new(success: false, error_message: validation[:error], error_type: :validation_error) unless validation[:valid]

  # ... resto do código
end
```

---

### 3. Resolver Problema de Segurança (API Key na URL)

#### ❌ Problema Atual
```ruby
HTTParty.post("https://api.telegram.org/bot#{api_key}/sendMessage", ...)
# API key visível em logs HTTP
```

#### ✅ Solução: Sanitizar Logs

```ruby
# lib/telegram_simple_messenger/http_client.rb
module TelegramSimpleMessenger
  class HttpClient
    def self.post(api_key, endpoint, body:, timeout: 10)
      url = build_url(api_key, endpoint)

      response = HTTParty.post(
        url,
        body: body,
        headers: headers,
        timeout: timeout,
        # Desabilitar logging automático
        logger: logger,
        log_level: :info,
        log_format: :curl
      )

      response
    rescue Net::OpenTimeout => e
      raise TimeoutError, "Request timed out after #{timeout} seconds"
    rescue Net::ReadTimeout => e
      raise TimeoutError, "Read timed out after #{timeout} seconds"
    rescue SocketError => e
      raise NetworkError, "Network error: #{e.message}"
    end

    private

    def self.build_url(api_key, endpoint)
      base_url = ENV.fetch("TELEGRAM_API_BASE_URL", "https://api.telegram.org")
      "#{base_url}/bot#{api_key}/#{endpoint}"
    end

    def self.headers
      {
        "Content-Type" => "application/json",
        "User-Agent" => "TelegramSimpleMessenger/#{VERSION} Ruby/#{RUBY_VERSION}"
      }
    end

    def self.logger
      return @logger if defined?(@logger)

      @logger = Logger.new($stdout)
      @logger.formatter = proc do |severity, datetime, progname, msg|
        # Sanitizar API key dos logs
        sanitized_msg = msg.gsub(/bot\d+:[A-Za-z0-9_-]+/, "bot[REDACTED]")
        "[#{datetime}] #{severity} -- #{sanitized_msg}\n"
      end
      @logger
    end
  end
end
```

---

## 🟡 REFATORAÇÕES IMPORTANTES

### 4. Configuração Thread-Safe

#### ❌ Problema Atual
```ruby
class << self
  attr_accessor :default_api_key, :default_chat_id
end
```

#### ✅ Solução 1: Configuração Imutável

```ruby
# lib/telegram_simple_messenger/configuration.rb
module TelegramSimpleMessenger
  class Configuration
    attr_reader :api_key, :chat_id, :timeout, :logger

    def initialize(api_key: nil, chat_id: nil, timeout: 10, logger: Logger.new($stdout))
      @api_key = api_key
      @chat_id = chat_id
      @timeout = timeout
      @logger = logger
      freeze  # Tornar imutável
    end

    def merge(options = {})
      Configuration.new(
        api_key: options[:api_key] || @api_key,
        chat_id: options[:chat_id] || @chat_id,
        timeout: options[:timeout] || @timeout,
        logger: options[:logger] || @logger
      )
    end
  end

  class << self
    def configuration
      @configuration ||= Configuration.new
    end

    def configure
      @configuration = Configuration.new
      yield(@configuration) if block_given?
      @configuration.freeze
    end

    def reset_configuration!
      @configuration = Configuration.new
    end
  end
end
```

**Uso:**
```ruby
# Configuração
TelegramSimpleMessenger.configure do |config|
  config.api_key = "123456:ABC-DEF"
  config.chat_id = "123456789"
  config.timeout = 15
end

# Sobrescrever em runtime (thread-safe)
result = TelegramSimpleMessenger.send_message(
  "Hello",
  api_key: "different_key"  # Não afeta outras threads
)
```

#### ✅ Solução 2: Thread-Local Storage

```ruby
def self.default_api_key
  Thread.current[:telegram_api_key] || @default_api_key
end

def self.default_api_key=(value)
  Thread.current[:telegram_api_key] = value
end

def self.default_chat_id
  Thread.current[:telegram_chat_id] || @default_chat_id
end

def self.default_chat_id=(value)
  Thread.current[:telegram_chat_id] = value
end
```

---

### 5. Implementar Logging Estruturado

```ruby
# lib/telegram_simple_messenger/logger.rb
module TelegramSimpleMessenger
  class TelegramLogger
    def initialize(logger = nil)
      @logger = logger || Logger.new($stdout)
      @logger.level = ENV.fetch("TELEGRAM_LOG_LEVEL", "info").upcase
    end

    def log_request(message:, chat_id:, options: {})
      @logger.info do
        {
          event: "telegram_message_sent",
          message_length: message.length,
          chat_id: sanitize_chat_id(chat_id),
          options: options.except(:api_key),
          timestamp: Time.now.iso8601
        }.to_json
      end
    end

    def log_success(response:, duration:)
      @logger.info do
        {
          event: "telegram_message_success",
          message_id: response.dig("result", "message_id"),
          duration_ms: (duration * 1000).round(2),
          timestamp: Time.now.iso8601
        }.to_json
      end
    end

    def log_error(error_type:, error_message:, duration: nil)
      @logger.error do
        {
          event: "telegram_message_error",
          error_type: error_type,
          error_message: error_message,
          duration_ms: duration ? (duration * 1000).round(2) : nil,
          timestamp: Time.now.iso8601
        }.to_json
      end
    end

    private

    def sanitize_chat_id(chat_id)
      # Ofuscar parcialmente para privacidade
      chat_id.to_s.gsub(/\d{3,}/) { |match| match[0..2] + ("*" * (match.length - 3)) }
    end
  end
end
```

**Integração:**
```ruby
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id)
  start_time = Time.now
  logger = TelegramLogger.new

  logger.log_request(message: message, chat_id: chat_id)

  # ... validações e envio

  if result.success?
    logger.log_success(response: result.response, duration: Time.now - start_time)
  else
    logger.log_error(
      error_type: result.error_type,
      error_message: result.error_message,
      duration: Time.now - start_time
    )
  end

  result
end
```

---

### 6. Implementar Builder Pattern para Extensibilidade

```ruby
# lib/telegram_simple_messenger/message_builder.rb
module TelegramSimpleMessenger
  class MessageBuilder
    attr_reader :text, :chat_id, :api_key, :options

    def initialize(text)
      @text = text
      @options = {}
    end

    def to(chat_id)
      @chat_id = chat_id
      self
    end

    def with_api_key(api_key)
      @api_key = api_key
      self
    end

    # Opções do Telegram API
    def parse_mode(mode)
      @options[:parse_mode] = mode  # "Markdown", "HTML", "MarkdownV2"
      self
    end

    def disable_notification
      @options[:disable_notification] = true
      self
    end

    def disable_web_preview
      @options[:disable_web_page_preview] = true
      self
    end

    def reply_to(message_id)
      @options[:reply_to_message_id] = message_id
      self
    end

    def with_keyboard(keyboard)
      @options[:reply_markup] = keyboard
      self
    end

    def send
      TelegramSimpleMessenger.send_message(
        @text,
        api_key: @api_key,
        chat_id: @chat_id,
        **@options
      )
    end

    alias_method :deliver, :send
  end

  # Método helper
  def self.message(text)
    MessageBuilder.new(text)
  end
end
```

**Uso:**
```ruby
# API Fluente
TelegramSimpleMessenger
  .message("Hello *World*!")
  .to("123456789")
  .parse_mode("Markdown")
  .disable_notification
  .send

# Com reply
TelegramSimpleMessenger
  .message("Replying to you")
  .to("123456789")
  .reply_to(456)
  .send

# Com teclado inline
keyboard = {
  inline_keyboard: [
    [{ text: "Option 1", callback_data: "opt1" }],
    [{ text: "Option 2", callback_data: "opt2" }]
  ]
}

TelegramSimpleMessenger
  .message("Choose an option:")
  .to("123456789")
  .with_keyboard(keyboard)
  .send
```

---

### 7. Adicionar Retry Logic com Exponential Backoff

```ruby
# lib/telegram_simple_messenger/retry_policy.rb
module TelegramSimpleMessenger
  class RetryPolicy
    DEFAULT_MAX_RETRIES = 3
    DEFAULT_BASE_DELAY = 1  # segundo

    def initialize(max_retries: DEFAULT_MAX_RETRIES, base_delay: DEFAULT_BASE_DELAY)
      @max_retries = max_retries
      @base_delay = base_delay
    end

    def execute
      attempt = 0

      begin
        attempt += 1
        yield
      rescue TimeoutError, NetworkError, ApiError => e
        if should_retry?(attempt, e)
          delay = calculate_delay(attempt)
          logger.warn("Retry attempt #{attempt}/#{@max_retries} after #{delay}s due to: #{e.message}")
          sleep(delay)
          retry
        else
          raise
        end
      end
    end

    private

    def should_retry?(attempt, error)
      return false if attempt >= @max_retries

      # Não retenta erros de validação ou configuração
      return false if error.is_a?(ValidationError) || error.is_a?(ConfigurationError)

      # Retenta timeouts e erros 5xx
      true
    end

    def calculate_delay(attempt)
      # Exponential backoff: 1s, 2s, 4s, 8s...
      @base_delay * (2 ** (attempt - 1)) + rand(0..1)  # Adiciona jitter
    end

    def logger
      @logger ||= Logger.new($stdout)
    end
  end
end
```

**Integração:**
```ruby
def self.send_message(message, api_key = default_api_key, chat_id = default_chat_id, retry_policy: RetryPolicy.new)
  # ... validações

  retry_policy.execute do
    response = HttpClient.post(api_key, "sendMessage", body: {
      chat_id: chat_id,
      text: message
    })

    # ... processar resposta
  end
end

# Uso customizado
result = TelegramSimpleMessenger.send_message(
  "Important message",
  retry_policy: RetryPolicy.new(max_retries: 5, base_delay: 2)
)
```

---

### 8. Implementar Dependency Injection para HTTP Client

```ruby
# lib/telegram_simple_messenger/http_adapters/httparty_adapter.rb
module TelegramSimpleMessenger
  module HttpAdapters
    class HttpPartyAdapter
      def post(url, body:, headers: {}, timeout: 10)
        HTTParty.post(url, {
          body: body,
          headers: headers,
          timeout: timeout
        })
      end
    end

    # Adapter alternativo (exemplo com Faraday)
    class FaradayAdapter
      def post(url, body:, headers: {}, timeout: 10)
        conn = Faraday.new(url: url) do |f|
          f.options.timeout = timeout
          f.adapter Faraday.default_adapter
        end

        conn.post do |req|
          req.headers.merge!(headers)
          req.body = body
        end
      end
    end
  end
end
```

**Configuração:**
```ruby
TelegramSimpleMessenger.configure do |config|
  config.http_adapter = HttpAdapters::HttpPartyAdapter.new
  # ou
  config.http_adapter = HttpAdapters::FaradayAdapter.new
end
```

---

## 🟢 MELHORIAS DE QUALIDADE

### 9. Documentação YARD Completa

```ruby
module TelegramSimpleMessenger
  # Sends messages to Telegram chats using the Telegram Bot API.
  #
  # @example Basic usage
  #   TelegramSimpleMessenger.send_message("Hello World!")
  #
  # @example With custom credentials
  #   TelegramSimpleMessenger.send_message(
  #     "Alert!",
  #     api_key: "123456:ABC-DEF",
  #     chat_id: "987654321"
  #   )
  #
  # @example Using builder pattern
  #   TelegramSimpleMessenger
  #     .message("Formatted *text*")
  #     .to("123456789")
  #     .parse_mode("Markdown")
  #     .send
  #
  # @param message [String] The message text to send (max 4096 characters)
  # @param api_key [String, nil] Telegram Bot API key (defaults to configured value)
  # @param chat_id [String, Integer, nil] Target chat ID or @username (defaults to configured value)
  # @param options [Hash] Additional options for the Telegram API
  # @option options [String] :parse_mode Message formatting ("Markdown", "HTML", "MarkdownV2")
  # @option options [Boolean] :disable_notification Send silently
  # @option options [Boolean] :disable_web_page_preview Disable link previews
  # @option options [Integer] :reply_to_message_id Message ID to reply to
  # @option options [Hash] :reply_markup Inline keyboard or custom keyboard
  #
  # @return [Result] Result object with success status and response data
  #
  # @raise [ValidationError] If message, api_key, or chat_id is invalid
  # @raise [TimeoutError] If request times out
  # @raise [ApiError] If Telegram API returns an error
  # @raise [NetworkError] If network connection fails
  #
  # @see https://core.telegram.org/bots/api#sendmessage Telegram Bot API Documentation
  #
  def self.send_message(message, api_key: default_api_key, chat_id: default_chat_id, **options)
    # ...
  end
end
```

---

### 10. Testes Abrangentes

```ruby
# spec/telegram_simple_messenger_spec.rb
RSpec.describe TelegramSimpleMessenger do
  let(:api_key) { "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11" }
  let(:chat_id) { "123456789" }
  let(:message) { "Test message" }

  describe ".send_message" do
    context "when successful" do
      before do
        stub_request(:post, "https://api.telegram.org/bot#{api_key}/sendMessage")
          .with(body: { chat_id: chat_id, text: message })
          .to_return(
            status: 200,
            body: { ok: true, result: { message_id: 123 } }.to_json,
            headers: { "Content-Type" => "application/json" }
          )
      end

      it "returns successful result" do
        result = described_class.send_message(message, api_key: api_key, chat_id: chat_id)

        expect(result).to be_success
        expect(result.message_id).to eq(123)
      end
    end

    context "when validation fails" do
      it "returns validation error for nil message" do
        result = described_class.send_message(nil, api_key: api_key, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_type).to eq(:validation_error)
        expect(result.error_message).to include("cannot be nil")
      end

      it "returns validation error for empty message" do
        result = described_class.send_message("   ", api_key: api_key, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_type).to eq(:validation_error)
      end

      it "returns validation error for too long message" do
        long_message = "a" * 5000
        result = described_class.send_message(long_message, api_key: api_key, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_message).to include("too long")
      end

      it "returns configuration error for missing API key" do
        result = described_class.send_message(message, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_type).to eq(:configuration_error)
      end
    end

    context "when API returns error" do
      before do
        stub_request(:post, "https://api.telegram.org/bot#{api_key}/sendMessage")
          .to_return(
            status: 400,
            body: { ok: false, description: "Bad Request: chat not found" }.to_json
          )
      end

      it "returns API error" do
        result = described_class.send_message(message, api_key: api_key, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_type).to eq(:api_error)
        expect(result.error_message).to include("Bad Request")
      end
    end

    context "when network timeout occurs" do
      before do
        stub_request(:post, "https://api.telegram.org/bot#{api_key}/sendMessage")
          .to_timeout
      end

      it "returns timeout error" do
        result = described_class.send_message(message, api_key: api_key, chat_id: chat_id)

        expect(result).to be_failure
        expect(result.error_type).to eq(:timeout_error)
      end
    end

    context "when using builder pattern" do
      before do
        stub_request(:post, "https://api.telegram.org/bot#{api_key}/sendMessage")
          .with(body: hash_including(parse_mode: "Markdown"))
          .to_return(status: 200, body: { ok: true, result: { message_id: 456 } }.to_json)
      end

      it "supports fluent API" do
        result = described_class
          .message("*Bold text*")
          .to(chat_id)
          .with_api_key(api_key)
          .parse_mode("Markdown")
          .send

        expect(result).to be_success
      end
    end
  end

  describe "thread safety" do
    it "handles concurrent requests with different configs" do
      threads = 10.times.map do |i|
        Thread.new do
          described_class.send_message("Message #{i}", api_key: "key_#{i}", chat_id: "chat_#{i}")
        end
      end

      expect { threads.each(&:join) }.not_to raise_error
    end
  end
end
```

---

## 📋 CHECKLIST DE IMPLEMENTAÇÃO

### Fase 1: Correções Críticas (Semana 1)
- [ ] Implementar Result Object Pattern
- [ ] Adicionar validações robustas
- [ ] Corrigir problema de segurança (sanitizar logs)
- [ ] Padronizar tratamento de erros
- [ ] Adicionar testes para todos os casos

### Fase 2: Melhorias Importantes (Semana 2)
- [ ] Implementar configuração thread-safe
- [ ] Adicionar logging estruturado
- [ ] Implementar timeout configurável
- [ ] Adicionar retry logic
- [ ] Melhorar headers HTTP

### Fase 3: Extensibilidade (Semana 3)
- [ ] Implementar Builder Pattern
- [ ] Suportar parâmetros avançados do Telegram
- [ ] Implementar Dependency Injection
- [ ] Adicionar adaptadores HTTP alternativos

### Fase 4: Documentação e Qualidade (Semana 4)
- [ ] Adicionar documentação YARD completa
- [ ] Expandir suite de testes (cobertura > 95%)
- [ ] Adicionar exemplos no README
- [ ] Criar guia de contribuição
- [ ] Configurar análise de código estática (RuboCop, Reek)

---

## 🎯 RESULTADO FINAL ESPERADO

### API Limpa e Consistente
```ruby
# Configuração
TelegramSimpleMessenger.configure do |config|
  config.api_key = ENV["TELEGRAM_API_KEY"]
  config.chat_id = ENV["TELEGRAM_CHAT_ID"]
  config.timeout = 15
  config.max_retries = 3
end

# Uso simples
result = TelegramSimpleMessenger.send_message("Hello!")
puts result.success? ? "✅ Sent!" : "❌ Failed: #{result.error_message}"

# Uso avançado com builder
TelegramSimpleMessenger
  .message("*Important Alert*")
  .to("@my_channel")
  .parse_mode("Markdown")
  .disable_notification
  .with_retry(max_attempts: 5)
  .send

# Uso com exceções
begin
  TelegramSimpleMessenger.send_message!("Critical alert")
rescue TelegramSimpleMessenger::ValidationError => e
  logger.error("Invalid message: #{e}")
rescue TelegramSimpleMessenger::ApiError => e
  logger.error("Telegram API error: #{e}")
end
```

---

**Próximo Passo:** Começar implementação pela Fase 1 (correções críticas).
