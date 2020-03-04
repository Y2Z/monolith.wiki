1. run `docker build -t Y2Z/monolith .`

2. create a file named `monolith` which contains:
```sh
#!/bin/sh
docker run --rm -ti \
    -v $(pwd):/data \
    --user $(id --user) \
    Y2Z/monolith \
    monolith
    "$@"
```
3. make that file executable and put into your `PATH`
4. then use it like this: `monolith [options] <URL> | cat > document.html`
