# Feature Plan: In-game Ask-to-Join (Essential Social DM) + Linux Discord RPC

## English

### Plan A (Reuse existing Discord join request packet branch created)
- Create a backup branch for Plan A before starting implementation.
- Define join secret format extension (source=dm, expiry timestamp, mode).
- Add helper to build/parse/validate join secrets (expiry + mode checks).
- Update `DiscordIntegration.getAddress(joinSecret)` to parse new format and reject expired tokens.
- Add DM context menu action "Request Join" in Essential Social chat UI.
- Add `/eask <friend> [duration]` command and duration parsing (e.g., 5m, 1h, 1d).
- Send `SocialDiscordRequestJoinServerPacket(target, secret)` from requester.
- Update `SocialDiscordRequestJoinServerPacketHandler` to validate expiry/source before prompting.
- Reuse existing accept/deny UI (`PartyManager.shouldAllowUserToJoin`).
- On accept:
  - SPS: add requester to invited users.
  - Multiplayer: re-invite or add to invited set.
- On deny/expired: notify requester (toast/notification in Social chat).
- Add logging for expired/invalid secrets.
- Update any help/tooltip text to mention in-game requests (optional).
- Manual tests: SPS accept/deny, multiplayer accept/deny, expired token, reuse before expiry, non-friend confirmation.

### Plan B (New packet, new branch created)
- Create a new git branch for Plan B (name to be decided).
- Add new request/response packets under `subprojects/infra/.../packet/social`.
- Add new packet handler under `src/main/kotlin/gg/essential/network/connectionmanager/social/handler/`.
- Register new handler in `SocialManager`.
- Wire UI/command to use new packet flow.

### Linux Discord RPC troubleshooting
- Determine Discord build type (deb/rpm/flatpak/snap) and socket path.
- Add debug logs around IPC connect failures in `DiscordIntegration`.
- Verify IPC socket path (e.g., `/run/user/<uid>/discord-ipc-0`).
- Add override for IPC path via system property or env var if needed.
- Test on Wayland vs X11/XWayland and document results.

---

## 中文（繁體）

### 方案 A（重用現有 Discord Join Request 封包）
- 在開始實作前，先建立 Plan A 的備份分支。
- 定義新的 join secret 格式（source=dm、過期時間戳、模式）。
- 新增 join secret 建立/解析/驗證的工具方法（過期驗證 + 模式驗證）。
- 更新 `DiscordIntegration.getAddress(joinSecret)` 以解析新格式並拒絕過期的請求。
- 在 Essential 社交聊天介面的私訊選單中新增「請求加入」入口。
- 新增 `/eask <friend> [duration]` 指令並解析時長（例如 5m、1h、1d）。
- 請求方送出 `SocialDiscordRequestJoinServerPacket(target, secret)`。
- 更新 `SocialDiscordRequestJoinServerPacketHandler` 在彈出確認前驗證來源/過期。
- 重用現有接受/拒絕 UI（`PartyManager.shouldAllowUserToJoin`）。
- 接受後流程：
  - SPS：將請求方加入 invited users。
  - Multiplayer：重新邀請或加入 invited 集合。
- 拒絕/過期後：通知請求方（社交聊天 toast/notification）。
- 新增過期/非法 secret 的日誌。
-（可選）更新說明或提示文字以描述遊戲內請求。
- 手動測試：SPS 接受/拒絕、多人伺服器接受/拒絕、過期 token、過期前重用、非好友確認。

### 方案 B（新封包 + 新分支）
- 新建 Plan B 分支（分支名待定）。
- 在 `subprojects/infra/.../packet/social` 新增新的請求/回應封包。
- 在 `src/main/kotlin/gg/essential/network/connectionmanager/social/handler/` 新增新的 handler。
- 在 `SocialManager` 註冊新的 handler。
- UI/指令切換為新的封包通訊流程。

### Linux Discord RPC 排查
- 確認 Discord 發行包型（deb/rpm/flatpak/snap）與 socket 路徑。
- 在 `DiscordIntegration` 新增 IPC 連線失敗的除錯日誌。
- 驗證 IPC socket 路徑（例如 `/run/user/<uid>/discord-ipc-0`）。
- 如有需要，新增 system property 或環境變數以覆蓋 IPC 路徑。
- 在 Wayland 與 X11/XWayland 環境下測試並記錄結果。
