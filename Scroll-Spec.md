# Scroll Specification

A brief outline of what a Scroll provides. First off, the `Scroll` is a class that is inherited which in turn provides several basic necessities.

```ruby
class Nginx < Scroll; end
```

Several "helpers" are then exposed at the class level such as *depends_on* and inline templating:

```ruby
class Nginx < Scroll
  depends_on "nginx-full" # This would immediately apt-get install this package if being called from an Install hook

  def add_host(server_name, application_type, template = 'vhost.conf')
    if application_type == :php
      # do some templating magic to setup php and add a vhost for that
      inline_template template, "/etc/nginx/sites-enabled/#{server_name}"
    end
  end
end

__END__

@@ vhost.conf

server {
  host
}
```

In the actual hooks of the charm we can then load those scrolls:

```ruby

class Install < Hook
  scroll :nginx, method: nginx, alias: webserver

  nginx.add_host('www.example.com', application_type: :php)
  puts webserver.version

  run 'ls -l /etc/nginx/sites-enabled/'

end
