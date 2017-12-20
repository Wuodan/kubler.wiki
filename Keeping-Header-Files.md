By default Kubler will purge header files (`/usr/include/*.h`) to reduce space requirements.

If you want to keep the headers in `build.sh`, set `_keep_headers` to true. e.g.

### build.sh
```bash
_keep_headers=true
```