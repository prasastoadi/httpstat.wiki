- [Auto-Fixed](https://github.com/prasastoadi/httpstat/wiki/coala-Report#Auto-Fixes)
  - [apply-patches-sans-whitespace-changes.diff](https://github.com/prasastoadi/httpstat/wiki/coala-Report#apply-patches-sans-whitespace-changes.diff)
  - [apply-patches-with-whitespace-changes](https://github.com/prasastoadi/httpstat/wiki/coala-Report#apply-patches-with-whitespace-changes)

# Auto-Fixed

https://travis-ci.org/prasastoadi/httpstat/builds/177451315

Status: Red ![build status](https://api.travis-ci.org/prasastoadi/httpstat.svg?branch=dnm-coala-ci-auto-patched)

## apply-patches-sans-whitespace-changes.diff

    git --no-pager diff --ignore-all-space --ignore-blank-lines
    diff --git a/README.md b/README.md
    index f775f49..a1c2bed 100644
    --- a/README.md
    +++ b/README.md
    @@ -72,8 +68,8 @@ HTTPSTAT_SHOW_SPEED=true httpstat http://cachefly.cachefly.net/10mb.test
     ...
     speed_download: 3193.3 KiB/s, speed_upload: 0.0 KiB/s
     ```
    -</details>
     
    +</details>
     
     <details>
     <summary><strong><code>HTTPSTAT_SAVE_BODY</code></strong></summary>
    @@ -99,8 +94,7 @@ HTTP/2 200
     
     > cURL must be compiled with nghttp2 to enable http2 feature
     > ([#12](https://github.com/reorx/httpstat/issues/12)).
    -</details>
    -
    +> </details>
     
     <details>
     <summary><strong><code>HTTPSTAT_DEBUG</code></strong></summary>
    diff --git a/httpstat.py b/httpstat.py
    index df4f396..66dabe0 100644
    --- a/httpstat.py
    +++ b/httpstat.py
    @@ -25,7 +25,8 @@ if PY3:
         xrange = range
     
     
    -# Env class is copied from https://github.com/reorx/getenv/blob/master/getenv.py
    +# Env class is copied from
    +# https://github.com/reorx/getenv/blob/master/getenv.py
     class Env(object):
         prefix = 'HTTPSTAT'
         _instances = []
    @@ -84,7 +85,8 @@ http_template = """
     """[1:]
     
     
    -# Color code is copied from https://github.com/reorx/python-terminal-color/blob/master/color_simple.py
    +# Color code is copied from
    +# https://github.com/reorx/python-terminal-color/blob/master/color_simple.py
     ISATTY = sys.stdout.isatty()
     
     
    @@ -171,7 +173,8 @@ def main():
         lg = logging.getLogger('httpstat')
     
         # log envs
    -    lg.debug('Envs:\n%s', '\n'.join('  {}={}'.format(i.key, i.get('')) for i in Env._instances))
    +    lg.debug('Envs:\n%s', '\n'.join('  {}={}'.format(i.key, i.get(''))
    +                                    for i in Env._instances))
         lg.debug('Flags: %s', dict(
             show_body=show_body,
             show_ip=show_ip,
    @@ -215,10 +218,12 @@ def main():
         cmd_env.update(
             LC_ALL='C',
         )
    -    cmd_core = [curl_bin, '-w', curl_format, '-D', headerf.name, '-o', bodyf.name, '-s', '-S']
    +    cmd_core = [curl_bin, '-w', curl_format, '-D',
    +                headerf.name, '-o', bodyf.name, '-s', '-S']
         cmd = cmd_core + curl_args + [url]
         lg.debug('cmd: %s', cmd)
    -    p = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, env=cmd_env)
    +    p = subprocess.Popen(cmd, stdout=subprocess.PIPE,
    +                         stderr=subprocess.PIPE, env=cmd_env)
         out, err = p.communicate()
         if PY3:
             out, err = out.decode(), err.decode()
    @@ -241,7 +246,8 @@ def main():
             d = json.loads(out)
         except ValueError as e:
             print(yellow('Could not decode json: {}'.format(e)))
    -        print('curl result:', p.returncode, grayscale[16](out), grayscale[16](err))
    +        print('curl result:', p.returncode,
    +              grayscale[16](out), grayscale[16](err))
             quit(None, 1)
         for k in d:
             if k.startswith('time_'):
    @@ -292,7 +298,8 @@ def main():
             if body_len > body_limit:
                 print(body[:body_limit] + cyan('...'))
                 print()
    -            s = '{} is truncated ({} out of {})'.format(green('Body'), body_limit, body_len)
    +            s = '{} is truncated ({} out of {})'.format(
    +                green('Body'), body_limit, body_len)
                 if save_body:
                     s += ', stored in: {}'.format(bodyf.name)
                 print(s)

## apply-patches-with-whitespace-changes

    $ git --no-pager diff --exit-code
    diff --git a/README.md b/README.md
    index f775f49..a1c2bed 100644
    --- a/README.md
    +++ b/README.md
    @@ -6,7 +6,6 @@ httpstat visualizes `curl(1)` statistics in a way of beauty and clarity.
     
     It is a **single file** Python script that has **no dependency** and is compatible with **Python 3**.
     
    -
     ## Installation
     
     There are three ways to get `httpstat`:
    @@ -17,7 +16,6 @@ There are three ways to get `httpstat`:
     
     - Through homebrew (macOS only): `brew install httpstat`
     
    -
     ## Usage
     
     Simply:
    @@ -52,7 +50,6 @@ Set to `true` to show response body in the output, note that body length
     is limited to 1023 bytes, will be truncated if exceeds. Default is `false`.
     </details>
     
    -
     <details>
     <summary><strong><code>HTTPSTAT_SHOW_IP</code></strong></summary>
     
    @@ -60,7 +57,6 @@ By default httpstat shows remote and local IP/port address.
     Set to `false` to disable this feature. Default is `true`.
     </details>
     
    -
     <details>
     <summary><strong><code>HTTPSTAT_SHOW_SPEED</code></strong></summary>
     
    @@ -72,8 +68,8 @@ HTTPSTAT_SHOW_SPEED=true httpstat http://cachefly.cachefly.net/10mb.test
     ...
     speed_download: 3193.3 KiB/s, speed_upload: 0.0 KiB/s
     ```
    -</details>
     
    +</details>
     
     <details>
     <summary><strong><code>HTTPSTAT_SAVE_BODY</code></strong></summary>
    @@ -82,7 +78,6 @@ By default httpstat stores body in a tmp file,
     set to `false` to disable this feature. Default is `true`
     </details>
     
    -
     <details>
     <summary><strong><code>HTTPSTAT_CURL_BIN</code></strong></summary>
     
    @@ -99,8 +94,7 @@ HTTP/2 200
     
     > cURL must be compiled with nghttp2 to enable http2 feature
     > ([#12](https://github.com/reorx/httpstat/issues/12)).
    -</details>
    -
    +> </details>
     
     <details>
     <summary><strong><code>HTTPSTAT_DEBUG</code></strong></summary>
    @@ -108,7 +102,6 @@ HTTP/2 200
     Set to `true` to see debugging logs. Default is `false`
     </details>
     
    -
     For convenience, you can export these environments in your `.zshrc` or `.bashrc`,
     example:
     
    diff --git a/httpstat.py b/httpstat.py
    index df4f396..66dabe0 100644
    --- a/httpstat.py
    +++ b/httpstat.py
    @@ -25,7 +25,8 @@ if PY3:
         xrange = range
     
     
    -# Env class is copied from https://github.com/reorx/getenv/blob/master/getenv.py
    +# Env class is copied from
    +# https://github.com/reorx/getenv/blob/master/getenv.py
     class Env(object):
         prefix = 'HTTPSTAT'
         _instances = []
    @@ -84,7 +85,8 @@ http_template = """
     """[1:]
     
     
    -# Color code is copied from https://github.com/reorx/python-terminal-color/blob/master/color_simple.py
    +# Color code is copied from
    +# https://github.com/reorx/python-terminal-color/blob/master/color_simple.py
     ISATTY = sys.stdout.isatty()
     
     
    @@ -171,7 +173,8 @@ def main():
         lg = logging.getLogger('httpstat')
     
         # log envs
    -    lg.debug('Envs:\n%s', '\n'.join('  {}={}'.format(i.key, i.get('')) for i in Env._instances))
    +    lg.debug('Envs:\n%s', '\n'.join('  {}={}'.format(i.key, i.get(''))
    +                                    for i in Env._instances))
         lg.debug('Flags: %s', dict(
             show_body=show_body,
             show_ip=show_ip,
    @@ -215,10 +218,12 @@ def main():
         cmd_env.update(
             LC_ALL='C',
         )
    -    cmd_core = [curl_bin, '-w', curl_format, '-D', headerf.name, '-o', bodyf.name, '-s', '-S']
    +    cmd_core = [curl_bin, '-w', curl_format, '-D',
    +                headerf.name, '-o', bodyf.name, '-s', '-S']
         cmd = cmd_core + curl_args + [url]
         lg.debug('cmd: %s', cmd)
    -    p = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, env=cmd_env)
    +    p = subprocess.Popen(cmd, stdout=subprocess.PIPE,
    +                         stderr=subprocess.PIPE, env=cmd_env)
         out, err = p.communicate()
         if PY3:
             out, err = out.decode(), err.decode()
    @@ -241,7 +246,8 @@ def main():
             d = json.loads(out)
         except ValueError as e:
             print(yellow('Could not decode json: {}'.format(e)))
    -        print('curl result:', p.returncode, grayscale[16](out), grayscale[16](err))
    +        print('curl result:', p.returncode,
    +              grayscale[16](out), grayscale[16](err))
             quit(None, 1)
         for k in d:
             if k.startswith('time_'):
    @@ -292,7 +298,8 @@ def main():
             if body_len > body_limit:
                 print(body[:body_limit] + cyan('...'))
                 print()
    -            s = '{} is truncated ({} out of {})'.format(green('Body'), body_limit, body_len)
    +            s = '{} is truncated ({} out of {})'.format(
    +                green('Body'), body_limit, body_len)
                 if save_body:
                     s += ', stored in: {}'.format(bodyf.name)
                 print(s)