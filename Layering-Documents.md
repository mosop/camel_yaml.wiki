```crystal
layer = Yaml.parse(<<-EOS
:): hello
EOS
).new_layer

layer.next_layer = Yaml.parse(<<-EOS
:(: bye
EOS
).new_layer

layer[":)"].s => # hello
layer[":("].s => # bye
```

## Previous First

```crystal
layer = Yaml.parse(<<-EOS
:): hello
EOS
).new_layer

layer.next_layer = Yaml.parse(<<-EOS
:): bye
EOS
).new_layer

layer[":)"].s => # hello
```

## Default Scope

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

layer = yaml.new_layer("production")
layer["db"]["adapter"].s # => postgresql
```