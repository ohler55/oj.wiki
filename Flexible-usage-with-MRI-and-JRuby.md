If you want MRI to use Oj, keep the same JSON interface. By doing this way, your code will also run with JRuby's JSON interface. Use the monkey patch below.

```ruby
if RUBY_ENGINE == 'ruby' and not ENV['DISABLE_OJ']
  require 'oj'
  Oj.mimic_JSON
end
```

See https://github.com/ohler55/oj/issues/456