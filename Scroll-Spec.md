# Scroll Specification

A brief outline of what a Scroll provides. First off, the `Scroll` is a class that is inherited which in turn provides several basic necessities.

```ruby
class Nginx < Scroll; end
```

Several "helpers" are then exposed at the class level:

```ruby
class Nginx < Scroll
  depends_on "nginx-full" # This would immediately apt-get install this package

  def add_host(
end