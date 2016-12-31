```crystal
yaml = Yaml.parse(<<-EOS
development:
  db:
    adapter: sqlite
production:
  db:
    adapter: postgresql
EOS
)

scope = yaml.new_scope("production")
scope["db"]["adapter"].s # => postgresql
```
