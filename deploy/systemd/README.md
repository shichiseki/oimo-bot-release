# systemd ユーザーサービス

PC 起動時に bot を自動起動し、落ちたら 10 秒後に再起動する。

## 設置

```bash
cp deploy/systemd/oimo-bot-release.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now oimo-bot-release
loginctl enable-linger "$USER"   # ログインしなくても起動させる (一度だけ)
```

## よく使うコマンド

```bash
systemctl --user status oimo-bot-release
journalctl --user -u oimo-bot-release -f
systemctl --user restart oimo-bot-release
```
