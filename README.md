# PUBGM login auto assets

Side files read by `pubgm_login_auto_single.py`:

- `config.json` — captcha app id, captcha base URL, entry URL, retry rounds.
- `requirements.txt` — Python dependencies installed by `--setup`.

Set:

```bash
export GITHUB_RAW_BASE=https://raw.githubusercontent.com/b20229276-maker/pubgm-login-auto-assets/main
python pubgm_login_auto_single.py --setup
python pubgm_login_auto_single.py --self-test
python pubgm_login_auto_single.py --captcha-only
python pubgm_login_auto_single.py
```
