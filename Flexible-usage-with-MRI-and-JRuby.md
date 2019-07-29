If you want MRI to use Oj, keep the same JSON interface. By doing this way, your code will also run with JRuby's JSON interface. Use the monkey patch below.

```ruby
if RUBY_ENGINE == 'ruby'
  require 'oj'

  Oj.default_options = {
    mode: :compat,
  }

  module JSON

    def self.parse json, opts = {}
      Oj.load json, opts
    rescue Oj::ParseError => e
      raise JSON::ParserError, e
    end

    def self.dump object, anIO = nil, limit = nil
      Oj.dump object
    end

    def self.generate object, opts = {}
      Oj.generate object, opts
    end

  end

end
```

See https://github.com/ohler55/oj/issues/456