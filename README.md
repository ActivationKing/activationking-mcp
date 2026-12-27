# ActivationKing MCP

Connect your AI assistant to your [ActivationKing](https://activationking.com) account.

ActivationKing runs photo booths, AI experiences and games at live events. This MCP server lets an AI agent (Claude, Cursor, and other MCP clients) read **your own** ActivationKing data, **create events and build their AI effects**, change your **event settings** and **white label branding**, **remote-control your booths** (and set up a signed-in device from scratch with Remote Admin), and manage your **Ops Calendar**: look up events and guest sessions, check credits, set up a new event with your own AI effect (upload a template, write the prompt, test it and set its cover), adjust a kiosk's screen texts, colors and timings, upload its background videos, turn on Brand Safety checks of guest photos, start, pause or drive a running booth and send it a photo, create or update companies, event jobs and deals, for example to push a deal won in your CRM straight into Ops as a job, and list, download and upload a job's files, such as the after-event reels video.

| | |
|---|---|
| Endpoint | `https://api.activationking.com/mcp` |
| Transport | MCP Streamable HTTP (stateless) |
| Auth | Sign in with your ActivationKing account (OAuth 2.1, PKCE) **or** `Authorization: Bearer ak_live_...` (personal API key) |
| Rate limit | 300 requests per minute per key |
| Reference | [llms.txt](https://api.activationking.com/llms.txt) · [llms-full.txt](https://api.activationking.com/llms-full.txt) · [OpenAPI](https://api.activationking.com/openapi/v1.json) · [Interactive docs](https://api.activationking.com/docs) |

This repository holds the connection guide, a Claude Code plugin and the MCP Registry manifest. The server itself is hosted by ActivationKing; there is nothing to install or run.

## 1. Choose how to sign in

- **Claude (claude.ai, Claude Desktop, mobile) and ChatGPT:** no key needed. You add the server as a connector (Claude) or custom plugin (ChatGPT) and sign in with your ActivationKing account; see [Claude: connector](#claude-claudeai-claude-desktop-mobile-connector) and [ChatGPT](#chatgpt).
- **Claude Code, Cursor and other clients:** use a personal API key (below). Claude Code can also sign in with your account instead (see [Claude Code: server only](#claude-code-server-only)).

### Get an API key

1. Sign in at [activationking.com/dashboard/api-keys](https://activationking.com/dashboard/api-keys).
2. Create a key. It starts with `ak_live_` and is shown once.
3. With the Claude Code plugin you paste the key during the install (see below). For the other clients, store it as an environment variable rather than pasting it into config files:

```bash
# macOS / Linux
export ACTIVATIONKING_API_KEY="ak_live_..."
```

```powershell
# Windows (persists for new terminals)
setx ACTIVATIONKING_API_KEY "ak_live_..."
```

A key only sees the data of the user who created it. Ops Calendar tools additionally follow that user's role in each organization.

## 2. Connect your client

### Claude (claude.ai, Claude Desktop, mobile): connector

1. In Claude open **Customize > Connectors**, then **Add > Add custom connector**.
2. Name: `ActivationKing`, MCP server URL: `https://api.activationking.com/mcp`, then **Continue**.
3. Keep the detected settings (**Sign in now**, **Register automatically**) and click **Add**.
4. Click **Connect**. activationking.com opens: sign in if asked, check the account shown and click **Connect & Continue**. You return to Claude with *Connected to ActivationKing*.
5. Choose per tool whether Claude may use it without asking. Write tools (settings, white label, booth commands, Ops) should stay on *Needs approval*.

The connector is added to your Claude account, so it also works in Claude Desktop and the mobile apps. To disconnect, open the connector and click **Disconnect**. Access tokens last one hour and renew automatically for 30 days of use; after that Claude asks you to sign in again.

On a Team or Enterprise plan an owner may have to add the connector for the organization first.

Claude keeps the connector's tool list from when it was added. If a newly announced tool doesn't show up, remove the connector and add it again.

### Claude Code: plugin (recommended)

The plugin adds the server and a skill that teaches Claude how to use the tools safely.

```text
/plugin marketplace add activationking/activationking-mcp
/plugin install activationking@activationking
```

During the install Claude Code asks for your **ActivationKing API key** (`ak_live_...`). It is stored in Claude Code's secure credential store, not in a config file, and no environment variable is needed. Restart Claude Code, then check `/mcp`: `plugin:activationking:activationking` should show as connected.

- To change the key later: `/plugin configure activationking@activationking`.
- From a terminal: `claude plugin install activationking@activationking --config api_key=ak_live_...` (or pipe `{"api_key":"ak_live_..."}` to `claude plugin configure activationking@activationking --values-stdin`).
- Until a key is set the plugin's server is not started, so you won't see a sign-in prompt for it. If `/mcp` shows the server as failed, the key was revoked or mistyped: create a new one and run `/plugin configure` again.
- Upgrading from plugin 1.2.x: the plugin no longer reads `ACTIVATIONKING_API_KEY`. Run `/plugin configure activationking@activationking` once and paste your key.

### Claude Code: server only

Sign in with your ActivationKing account (no key):

```bash
claude mcp add --transport http activationking https://api.activationking.com/mcp
```

Then run `/mcp` in Claude Code, pick `activationking` and choose **Authenticate**; your browser opens activationking.com to approve.

Or with an API key:

```bash
claude mcp add --transport http activationking https://api.activationking.com/mcp   --header "Authorization: Bearer ${ACTIVATIONKING_API_KEY}"
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "activationking": {
      "url": "https://api.activationking.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ACTIVATIONKING_API_KEY}"
      }
    }
  }
}
```

### Claude Desktop (config file)

The connector above is the easiest way. If you prefer an API key in the config file: Claude Desktop's config file starts local servers, so use the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge (requires Node.js). Edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "activationking": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.activationking.com/mcp",
        "--header", "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer ak_live_..."
      }
    }
  }
}
```

### Other MCP clients

Any client that supports Streamable HTTP with a custom header works: point it at `https://api.activationking.com/mcp` and send `Authorization: Bearer <your key>`.

### ChatGPT

No key needed: you add the server as a custom plugin and sign in with your ActivationKing account. Custom MCP servers are available on ChatGPT plans that allow them (if you don't see the option, check your plan or ask your workspace admin).

1. In ChatGPT open **Plugins** (left sidebar), then **Add > Add custom MCP server**.
2. Name: `ActivationKing`, Connection: **Server URL** `https://api.activationking.com/mcp`, Authentication: **OAuth**.
3. Optional: open **Advanced OAuth settings** to check what ChatGPT discovered: registration method *Dynamic Client Registration (DCR)*, default scope `mcp`, and the authorization, token and registration URLs on activationking.com / api.activationking.com. You don't need to change anything.
4. Tick **I understand and want to continue** and click **Create as a plugin**.
5. Click **Continue to ActivationKing**. activationking.com opens: sign in if asked, check the account shown and click **Connect & Continue**. You return to ChatGPT and *ActivationKing* appears under **Installed**.
6. Open the plugin and click **Try in chat**, or type `@ActivationKing` in a chat, for example: *"@ActivationKing list my 3 most recent events."*

ChatGPT asks for your approval before it calls a write tool. To disconnect, open the plugin's **Settings** in ChatGPT.

## 3. What you can do

Try prompts like:

- "List my events from last month and show the session count for each."
- "How many prints and AI credits did the event *Summer Launch* use?"
- "What's my AI credit balance?"
- "Create an event called *Acme Gala*, remove the default AI effects and make an effect from this template: put the guest into the poster."
- "Test the *Acme poster* effect, then use the result as its cover if it looks good."
- "On the *Summer Launch* photo booth, set the AI effect screen title to *Pick your style* and turn on surprise mode."
- "Change my white label button color to #E4007C and the app name to *Acme Booth*."
- "Which of my booths are online right now? Pause the one at *Summer Launch*."
- "On the *Summer Launch* booth, start a photo session and send it this picture: https://example.com/photo.jpg"
- "Create this CRM deal as an Ops job: client Acme, photo booth, 14–15 March in Berlin, price 2,400 EUR."
- "Move the Acme job's deal to *Won* and add a line for an extra print station."
- "Get the download links of the reels videos added to Ops since Monday."
- "Attach this setup photo to the Acme job: https://example.com/setup.jpg"

### Tools

The authoritative, always up-to-date list with every parameter is in [llms.txt](https://api.activationking.com/llms.txt) and [llms-full.txt](https://api.activationking.com/llms-full.txt). In short:

| Area | Tools |
|---|---|
| Account | `get_account`, `get_credit_balance`, `get_account_settings` |
| Events and sessions | `list_events`, `get_event`, `get_event_stats`, `list_event_sessions`, `get_session`, `create_event` (writes), `copy_event` (writes), `update_event` (writes), `delete_event` (writes), `clear_event_sessions` (writes) |
| AI effects (read) | `search_ai_effects`, `list_event_ai_effects`, `get_ai_effect_models`, `get_ai_effect`, `get_ai_effect_test_result`, `get_default_test_image` |
| AI effects (write) | `remove_event_ai_effects`, `add_ai_effect_to_event`, `create_ai_effect`, `update_ai_effect`, `set_ai_effect_cover`, `test_ai_effect`, `set_default_test_image` |
| Templates (print layouts) | `list_templates`, `get_template`, `create_template` (writes), `set_template_overlay` (writes), `set_template_layer` (writes), `set_template_print_options` (writes), `remove_template_from_event` (writes) |
| Face swap galleries | `list_face_swap_galleries`, `get_face_swap_gallery`, `list_event_face_swap_galleries`, `create_face_swap_gallery` (writes), `add_face_swap_target` (writes), `remove_face_swap_target` (writes), `add_face_swap_gallery_to_event` (writes), `remove_face_swap_gallery_from_event` (writes) |
| AI videos | `list_ai_video_library`, `list_event_ai_videos`, `add_ai_video_to_event` (writes), `remove_ai_video_from_event` (writes) |
| Spin Wheel | `list_wheel_slices`, `set_wheel_slices` (writes), `add_wheel_slice` (writes), `update_wheel_slice` (writes), `remove_wheel_slice` (writes) |
| Images and videos | `upload_image` (writes), `upload_media` (writes), `create_image_upload_link` (writes), `get_image_upload`, `get_file` |
| Event settings | `get_settings_catalog`, `get_event_settings`, `update_event_settings` (writes), `set_session_playlist` (writes), `get_survey_form`, `set_survey_form` (writes) |
| Brand Safety | `get_brand_safety_key`, `set_brand_safety_key` (writes), `delete_brand_safety_key` (writes) |
| White label | `get_white_label`, `update_white_label` (writes) |
| Remote control | `list_remote_booths`, `get_remote_booth`, `send_remote_command` (writes), `upload_remote_media` (writes) |
| Remote Admin (device setup) | `select_event` (writes), `sync_booth` (writes), `run_app` (writes), `stop_app` (writes), `navigate` (writes), `get_booth_language`, `set_booth_language` (writes), `get_booth_screenshot`, `get_booth_logs`, `get_camera_settings`, `set_camera_settings` (writes), `take_test_photo` (writes), `get_robot_status`, `test_robot_movement` (writes) |
| Glambot (robot arm) | `get_glambot_movements`, `update_glambot_movement` (writes) |
| Ops Calendar (read) | `ops_reference_data`, `ops_list_companies`, `ops_get_company`, `ops_list_jobs`, `ops_get_job`, `ops_get_deal`, `ops_list_job_files`, `ops_list_files` |
| Ops Calendar (write) | `ops_save_company`, `ops_save_job`, `ops_update_deal`, `ops_delete_company`, `ops_delete_job`, `ops_upload_job_file` |

How the event and AI effect tools work:

- **New event:** `create_event` takes a `name` and an optional `app` (default `com.activationking.photobooth`). It starts with your default event settings (a Photo Booth event without a capture mode starts with Photo on) and **no AI content**: add the effects you want with `create_ai_effect` / `add_ai_effect_to_event`. Pass `includeDefaults: true` only if you want the ActivationKing ready-made AI content (dozens of AI effects, AI motions, video effects, your default face swap gallery), as when an event is created in the app. **A new event has no templates:** add at least one with `create_template` before the booth runs a guest session, otherwise the first capture fails. The kiosk shows it after its next sync. `update_event` renames an event or changes its motto (subtitle; `""` clears it). `delete_event` needs `confirmName` equal to the event's current name; kiosks remove the event on their next sync, while sessions and media already shared stay.
- **Copying an event:** `copy_event` takes a `sourceEventId`, a `name` and an optional `motto` and creates a new event in one call with all of the source's settings (survey form, Spin Wheel slices and vouchers, share page design, images set in the settings) and the **same** AI effects, templates, face swap galleries, AI motions and video effects in the same order. These items are **shared** with the source event, not duplicated: editing an effect or template in the copy also changes it in the source. Sessions, leads and stats are not copied. Each call creates a new event; the reply lists what was copied (`copied`: settings, aiEffects, templates, faceSwapGalleries, aiMotions, videoToAiVideos). Only the event's owner can copy it; the kiosk shows the copy after its next sync. REST: `POST /v1/events/{eventId}/copy`.
- **Clearing sessions:** `clear_event_sessions` deletes an event's guest sessions, for example the test sessions before the event starts. With `confirm: false` (the default) it deletes nothing and only returns `wouldDelete`, the number of sessions it would remove; with `confirm: true` it deletes them and returns `deleted`. `beforeUtc` limits it to sessions that started before that time. It can't be undone: booths drop the sessions on their next sync and the share links of deleted sessions stop working. Only the event's owner can use it.
- **Finding an effect:** `search_ai_effects` searches your AI effects across all events by name, so you don't have to go through events one by one. Case and accent insensitive (Turkish letters too: `kurabiye` finds *Kurabiye Adam*). `searchPrompt: true` also searches your prompts; an empty `query` lists every effect that matches the filters. Filters: `eventId`, `appIdentifier`, `model` (model name or provider) and `includeLibraryDefaults` (default `false`: only your own effects). Each item lists the events of your account that use the effect. Newest first, `limit` 1-100 (default 50); returns `items`, `total` and `nextCursor` (pass it back as `cursor`). REST: `GET /v1/ai-effects/search`.
- **The event's effect list:** `list_event_ai_effects` returns the effects in kiosk order. `isLibraryDefault: true` is an ActivationKing default effect (read-only), `isYours: true` your own effect (with its prompt). `remove_event_ai_effects` with `allDefaults: true` removes every default effect, or pass `effectIds`; only the link to the event is removed, not the effect. `add_ai_effect_to_event` adds an existing effect (yours or a library effect) to the end of the list.
- **Images:** `upload_image` takes a public `https` url or base64 data with a `fileName` (JPG, PNG, HEIC or WebP, up to 30 MB) and returns an `imageId` and its `url`. When the photo is on the person's device or attached in a chat, `create_image_upload_link` returns a one-time page (`uploadUrl`, valid 60 minutes) where they upload it; `get_image_upload` then reports `waiting`, `uploading`, `done` (with `imageId`) or `expired`. Base64 in `upload_image` is heavy for a chat (a photo becomes tens of kilobytes of text in the conversation), so when the file is on the client side and the agent can run HTTP requests, prefer `create_image_upload_link` and send the file to `uploadUrl` as a multipart form POST with a `file` field, then read `get_image_upload`.
- **Videos:** `upload_image` accepts images only (a video returns `invalid_request`). For screen background videos, the attention grabber or the say-cheese video use `upload_media`: a public `https` url (preferred for videos) or base64, images (JPG, PNG, WebP, HEIC up to 30 MB) **or** videos (MP4, MOV, M4V, WebM up to 250 MB); the type is detected from the content. It returns `mediaId`, `kind` (`image` / `video`), `url`, `width`, `height` and `durationSeconds`; pass `mediaId` to a file setting in `update_event_settings`. `create_image_upload_link` accepts videos too: when it is `done`, `get_image_upload` returns `media` (`mediaId`, `kind`), and `image` (`imageId`) as well for images. REST: `POST /v1/media`.
- **Reading a file:** `get_file` takes a `fileId` (the file id of a file setting from `get_event_settings`, or any `mediaId` / `imageId`) and returns its direct download `url` with `kind` (`image`, `video` or `audio`), `fileName`, `extension`, `contentType`, `sizeBytes` and, when known, `width`, `height` and `durationSeconds`. Files of other accounts are not found. REST: `GET /v1/files/{fileId}`.
- **Models:** `get_ai_effect_models` lists the image models with credits per guest photo (`credits`), credits per test (`testCredits`), a typical generation time and notes. `provider` + `quality` select the model; the default is Nano Banana 2.1 at 1K. Nano Banana 3 (`provider: NanoBananaV3`, `quality` `Quality1K` / `Quality2K` / `Quality4K` / `Quality8K`; 8K only on this model) keeps faces and identity best, is slower than 2.1, and its 8K output is meant for large prints; read its credits from `get_ai_effect_models`.
- **Your own effect:** `create_ai_effect` takes `name`, `prompt`, optional `provider` / `quality`, `referenceImageIds` (template and reference images, in order, up to 6) and `eventId` to add it to an event right away. The model always gets the **guest's photo as the first image**, then the reference images in the given order, so write the prompt in English like: *"Use the template in the second image exactly as it is. Replace the person in it with the person in the first image, keeping their face and identity."* `update_ai_effect` changes only the fields you pass (`referenceImageIds` replaces the whole list). ActivationKing library effects can't be changed (`403 read_only_effect`). `faceSwapEnabled: true` (in `create_ai_effect` / `update_ai_effect`, returned by `get_ai_effect`) puts the guest's face onto the AI result with face swap after the effect runs; no extra credits, about 15 seconds longer.
- **Test before the event (two steps, spends credits):** `test_ai_effect` generates a test image and uses the effect's test credits (a failed test is refunded). `faceSwap: true|false` turns face swap on or off for that test only, to compare with and without, without changing the effect (same credits either way). The first call **without** `confirmCredits` generates nothing and returns `confirmation_required` with the price and your balance; after you agree, the assistant calls it again with `confirmCredits` set to that price. Without `testImageId` it uses the account's default test photo (`get_default_test_image` / `set_default_test_image`, shared with the app). `aspectRatio` sets the output shape: test with the ratio the event's template prints (`2:3` for a 4x6 portrait print; also `3:2`, `1:1`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`; empty = the test photo's ratio). It returns a `jobId`; `get_ai_effect_test_result` waits up to about 25 seconds (`running` means ask again) and, once `succeeded`, includes the result image so the assistant can show it to you.
- **Cover:** until a cover is set, the first reference image is the effect's cover on the kiosk. `set_ai_effect_cover` sets it, for example from an approved test result (`fromTest: true`) or any uploaded image. `coverSource` in the effect tells where the cover comes from (`reference` = the first reference image, no cover set yet).
- **Templates:** a template is the print / output layout the guest's result is placed in. `list_templates` and `get_template` show an event's templates (output size, layers, overlay frame). `create_template` creates one and adds it to the event (last in order): `content` is `capture` (plain photo), `aieffect` (AI effect result) or `faceswap`; `outputSize` `4x6` (portrait print, default), `6x4`, `2x6` (strip), `6x2`, `5x7`, `7x5`, `6x8`, `8x6`, `1x1`, `4x7`, `9x16` or `16x9`; `poseCount` 1–4 (1 = the photo fills the page, more = stacked in portrait or side by side in landscape); optional `name`, `backgroundColor` and `overlayImageId`, a full-page transparent PNG frame placed on top. `content: removebg` cuts the guest out of the background; `backgroundImageId` puts a full-page scene behind the photos. `photoArea` (`{x, y, width, height}` in canvas pixels, default the whole page; a 4x6 canvas is 1200x1800) is where the photos go, for example the transparent window of your frame; several poses are laid out inside it. `set_template_overlay` replaces the frame or removes it (`imageId: null`); `set_template_layer` moves or resizes one layer (layer ids from `get_template`, it must stay inside the canvas) and can set which photo a layer shows with `poseIndex` (1 = the first photo, 2 = the second...; 0 = auto, the first photo); pose layers are numbered from 1. **Print options** (as in the app's template editor > Print): `use2InchCut` (2-inch cut for photo strips), and for strips (`2x6` / `6x2`) only `combineTwoUp` (two guests' strips combined into one 4x6) and `printTwoAtOnce` (the same strip twice side by side on one 4x6). Pass them to `create_template` or change them later with `set_template_print_options` (omitted fields are kept); `get_template` and `list_templates` show them under `print`. New templates start with all three off. `remove_template_from_event` takes a template off the event (the template is kept); keep at least one before guests use the booth.
- Typical flow: `create_event` → `create_image_upload_link` / `upload_image` (template) → `create_ai_effect` (with `eventId`) → `test_ai_effect` → `get_ai_effect_test_result` (with `aspectRatio: "2:3"` for a 4x6 print) → `get_ai_effect_test_result` → adjust with `update_ai_effect` and test again → `set_ai_effect_cover` → `create_template` (`content: aieffect`, `outputSize: 4x6`, optional frame).
- **Face swap galleries:** a gallery is a set of scene images whose faces are replaced with the guest's face. `list_face_swap_galleries` (`isDefault`, `isPurchasedPackage`) and `get_face_swap_gallery` (scenes with the number of faces found) read them. `create_face_swap_gallery` makes an empty one; `add_face_swap_target` adds a scene from an uploaded image (an image without a face is rejected with `no_face`); `remove_face_swap_target` takes a scene out. `add_face_swap_gallery_to_event` / `remove_face_swap_gallery_from_event` / `list_event_face_swap_galleries` manage which galleries an event shows, in kiosk order.
- **AI videos:** `list_ai_video_library` lists your own and ActivationKing library content by `kind`: `aimotion` (a video made from the guest's photo) or `videotoaivideo` (re-imagines the guest's video). `add_ai_video_to_event` / `remove_ai_video_from_event` / `list_event_ai_videos` manage an event's list. Generation is charged when a guest uses it on the booth.
- The REST equivalents are under *Events*, *AI effects*, *Images*, *Templates*, *Face swap* and *AI videos* in the [OpenAPI](https://api.activationking.com/openapi/v1.json) (`POST /v1/events`, `/v1/events/{id}/ai-effects`, `/v1/ai-effects`, `/v1/images`, `/v1/events/{id}/templates`, `/v1/templates`, `PATCH /v1/templates/{id}/print`, `/v1/face-swap/galleries`, `/v1/events/{id}/face-swap-galleries`, `/v1/ai-videos/{kind}/library`, `/v1/events/{id}/ai-videos/{kind}`).

How the Spin Wheel tools work:

- **Flow:** `create_event` with `app: com.activationking.spinwheel` → `set_wheel_slices` → `update_event_settings` (Spin Wheel catalog).
- **The wheel:** `list_wheel_slices` returns the slices in order: `label`, `weight` (chance), prize `code`, `stock` (total, 0 = unlimited), `noPrize` (try again), `value`, `color` (null = palette), voucher pool and slice image (`imageUrl`). Every tool that returns slices includes `imageUrl`.
- **Stock and what is left:** slices and shop vouchers also return the read-only counts `given` (prizes already won in the current stock period, from sessions that reached the cloud) and `remaining` (`null` when stock is unlimited). `stock` is the **total** ever available, not what is left. To enter what is physically left, send `setRemaining` on the slice or voucher in `set_wheel_slices`, `add_wheel_slice` or `update_wheel_slice`: the server stores `stock = setRemaining + given`, and it overrides `stock`. `setRemaining: 0` marks a prize as used up once some were given; with nothing given yet it returns `400` (remove the slice or voucher instead). For a slice with vouchers, send it on each voucher, not on the slice (`400`). Sending `stock: 0` directly still means unlimited.
- **Set it first:** a new event has no saved slice list (the kiosk shows its built-in set until then). `set_wheel_slices` sets the whole wheel at once (4–12 slices, in order); always send the `id` of existing slices and vouchers, because given prizes are counted by id. Without an id a new slice or voucher is created and its count starts at 0; an id sent again after its voucher was removed gets its count back; a duplicate or invalid id returns `400`. Slices left out are removed with their images.
- **One slice:** `add_wheel_slice` adds one at the end (`label` up to 30 characters, `|` breaks the line; `weight` ≥ 1; `color` `#RRGGBB`; `imageId` an uploaded image shown on the slice; `vouchers` a shop voucher pool `[{id, shop, offer, code, stock, setRemaining}]`). Every slice field is optional in `add_wheel_slice` and `update_wheel_slice`. `update_wheel_slice` changes only the fields you pass (`color: ""` back to the palette, `imageId: ""` removes the image, `vouchers` replaces the pool; send voucher ids to keep their counts and logos). `remove_wheel_slice` removes a slice with its image; a wheel keeps at least 4 slices.
- **Prizes won:** in game events (Spin Wheel) each session from `list_event_sessions` / `get_session` has `prize`: `{prize, noPrize, code, prizeId, voucherId, voucherShop, voucherOffer}` with the prize name (`null` for a no-prize slice), whether it was a no-prize slice, the prize or voucher code, the slice id and, when a shop voucher was won, the voucher's id, shop and offer; `prize` is `null` for a session without a prize row. `get_event_stats` adds `prizes`: `{won, noPrize, byPrize: [{prize, count}]}` (`null` for an event without prizes).
- **Result panel:** `SwWinShowSliceImage` (default `false`) shows the image of the slice the wheel stopped on, large, next to the prize text.
- The REST equivalents are `/v1/events/{id}/wheel-slices` in the [OpenAPI](https://api.activationking.com/openapi/v1.json).

How the event settings tools work:

- **Account settings:** `get_account_settings` reads the settings that apply to every device and event of the account (for example `RemoteAdminEnabled`, `AccessCodePrintCount`, and whether a free-use code is set; the code itself is never returned). They are changed only by the account owner at [activationking.com/dashboard/user-settings](https://activationking.com/dashboard/user-settings).
- **Catalog first:** `get_settings_catalog` (optional `app`, default Photo Booth, and optional `group` such as `Payment`, `Colors` or `Microsite`) lists the settings an app allows through the API, with type (boolean, integer, number, string, color, enum), default, range or allowed values and a description. The full list is also in [llms-full.txt](https://api.activationking.com/llms-full.txt) under *Event settings catalog*. Currently available for Photo Booth (`com.activationking.photobooth`) and Spin Wheel (`com.activationking.spinwheel`: wheel model and colors, button, layout, texts, rules); other apps return `settings_not_supported`. In Spin Wheel, changing `SwWheelModel` (`gala`, `minimal`, `neon`, `carnival`, `marquee`, `festival`) resets the custom wheel colors to the model's defaults. Spin Wheel also has, among others, `SwWinRate` (target win chance; sets the weight of the no-prize slices), `SwDailyStockDays` / `SwDailyStockStart` (spread prize stock over event days), `SwSkipCta` (skip the start screen), `SwWheelButtonHidden`, `SwWheelIconPlacement` (`inner` / `outer`), `SwWheelHubImage` (file), `SwWheelSliceLabelColor2`, `WinCloseButton` and `WinTicketId` / `WinTicketIdEnabled`; the full list with ranges is in the catalog. Email verification before spinning: `SwIdentityValidation` (guests scan a QR and verify their email with a code), `SwIdentityRepeatPolicy` (`allow`, `noprize` or `block` when the same email plays again), `SwIdentityIdleSeconds` and the `Identity*` texts. Spin Wheel also has the `UIColorsTextOutline*` text outline settings.
- **Read:** `get_event_settings` returns an event's current values; `isSet: false` means the kiosk uses the default. File settings come as `{fileId, type, enabled, url}`: `url` is the direct download address of the file (`null` if the file is missing); `get_file` gives more detail.
- **Change only what you pass:** `update_event_settings` takes `{ "Key": value }` pairs; `null` resets a key to its default. If any value is invalid (`invalid_setting`), nothing is saved.
- **Payment (Photo Booth):** `QrPaymentActive` (`Enable` / `Disable`) turns on QR (online) payment on the payment screen; `FeaturePricingOption` sets what the guest pays for (`PrintDownload`, `PrintOnly`, `DownloadOnly`); `PricingTimingOption` sets when (`AtStartScreen` before the session, `AtSharingScreen` after the capture, `AfterSharingScreen` only when print or download is chosen). Together with `AccessCodeEnabled` this sets up the payment / code combination through the API. How many prints one code gives is an account setting on activationking.com.
- **Payments in sessions:** `get_session` and `list_event_sessions` include `payment`: `paymentMethod` (`qr`, `card` or `accessCode`), `sessionPricePaid`, `printPaidCount` and `printSpentCount`.
- **Free-use code (Photo Booth):** `AccessCodeEnabled: true` shows an *Enter code* option on the payment screen; a guest who enters the account's 4-digit code gets the session's print and download free. The code itself is set only in the account settings on activationking.com, not through the API.
- **Color theme (Photo Booth):** `UIColorsTheme` picks a preset for the guest screens (`purple-dream`, `ocean-breeze`, `sunset-glow`, `dark-mode`, `minimal-light`, or `custom`). A preset sets the background, primary, secondary, button background, button text and countdown colors together; a color you pass in the same request is kept, and `custom` keeps the current colors. `UIColorsButtonBG` is the fill and border of the session buttons (solid or gradient). Spin Wheel has its own wheel models and colors instead of `UIColorsTheme`. `UIColorsTextOutlineWidth` (0–10 px, 0 = off) puts an outline around all guest screen texts in the theme color named by `UIColorsTextOutlineColor` (`background`, `primary`, `secondary`, `buttonBG`, `buttonText` or `countdown`).
- **Operator dashboard button:** `WelcomeDashOpacity`, `CaptureDashOpacity`, `SharingDashOpacity` and `PauseDashOpacity` (`100`, `50`, `25` or `0` percent) set how visible the operator's dashboard button is on each screen; `0` hides it, and the hidden button then opens with 5 taps in the cell the operator chose.
- **Per-event share page branding (Photo Booth and Spin Wheel):** to give one event a different look from your account's white label (for example two brands on the same account), set `EventWhiteLabelOverrideEnabled: true` and the event's `EventMicroSite*` settings (group *Microsite*): `EventMicroSiteBackgroundColor`, `EventMicroSiteMainTextColor`, `EventMicroSiteSecondaryTextColor`, `EventMicroSiteButtonBGColor`, `EventMicroSiteButtonTextColor`, `EventMicroSiteQrBGColor`, `EventMicroSiteCountdownColor`, plus the title, company name and copyright texts and the logo and background file settings. Layout: `EventMicroSiteLogoPosition` (`Left`, `Center`), `EventMicroSiteLogoSize` (`Small`, `Medium`, `Large`), `EventMicroSiteTitlePosition` (`Right`, `Center`, `Hidden`), `EventMicroSiteCaptionText` (text under the photo; write links as `[text](https://address)`), `EventMicroSiteDownloadButtonStyle` (`Labeled`, `IconOnly`), `EventMicroSiteShareIconSize` (`Small`, `Large`: the WhatsApp, email, X and Facebook icons and the icon-only download button), `EventMicroSiteFooterVisible` and `EventMicroSiteMediaFrameVisible`. The defaults keep the current look.
- **File settings** (type `file`: screen backgrounds, logo, watermark, music; the catalog gives each one a group and a description of where the file is shown): pass the media id of an image, video or audio in your account (upload it first with `upload_media` or `create_image_upload_link`) or `{fileId, enabled}`. The kiosk downloads the files on its next sync.
- **Brand Safety (Photo Booth):** checks the guest's final photo before it can be shared, printed or downloaded. Settings (group *Brand safety*): `BrandSafety_Enabled`, `BrandSafety_Provider` (`ActivationKingBrandSuitability`: 1 credit per check, the same 8 brand-suitability labels as Zefr, judged by AI; `Zefr`: your own Zefr RAI key; `ActivationKingBasic`: free, checks sexual content, violence/gore and self-harm only), `BrandSafety_FailMode` (`Block` = the guest can't share when no decision can be made, or `Allow`), and the guest screen texts `BrandSafety_BlockedTitle` / `BrandSafety_BlockedMessage` (empty = the default text in the guest's language). With the `Zefr` provider, save the event's key with `set_brand_safety_key` (`eventId`, `apiKey`): it is checked with Zefr once (one quota unit), stored encrypted and **never returned**; only the last 4 characters come back as `keyHint`. `get_brand_safety_key` shows whether a key is saved (`configured`, `provider`, `keyHint`, `updatedAtUtc`); `delete_brand_safety_key` removes it (while the provider is still `Zefr`, checks then fail and `BrandSafety_FailMode` decides).
- **Music and survey:** `set_session_playlist` sets the music played during guest sessions (`tracks` = `{audioId, name, durationSeconds}` in play order, `mode` `sequential` or `shuffle`; it replaces the whole list and an empty list turns it off). `set_survey_form` sets the guest survey / lead form: `fields` (`{type: Name|Email|Phone|Text|Multiple|Options, label, required, options}`; `options` for Multiple/Options, at least 2) replaces all fields, `timing` is `AtStartScreen`, `AtSharingScreen` or `AfterSharingScreen`, `enabled` turns it on or off. The title and subtitle are the `LeadCaptureTitle` / `SurveySubtitle` settings. `get_survey_form` reads the current form: `enabled`, `timing`, `fields`, `title` and `subtitle` (REST `GET /v1/events/{eventId}/survey`).
- **Guest texts:** almost every text a guest sees is a catalog setting, for example the processing texts (`ProcessingPhotoText`, `ProcessingVideoText`), the sharing screen buttons (`SharingScreenSend`, `SharingScreenSaveToDevice`...), the print product name on the payment screen (`PrintProductName`, `PrintProductSubtitle`) and the texts guests see while a booth is remote-controlled (`RemoteGuest*`). Empty = the default text in the guest's language. Look them up with `get_settings_catalog` instead of guessing a key.
- The kiosk picks up the change on its **next sync**. With `SyncChangesWhileRunning` on (the default for new events since Photo Booth 3.15), changes to galleries, effects and templates also reach a running kiosk; when it is off, they sync only while the operator is in the Settings screens.

How the white label tools work:

- `get_white_label` / `update_white_label` take an optional `app` (default `com.activationking.photobooth`). App fields (`Enabled`, `AppName`, `HidePromoSections`) are per app; microsite fields (`MicrositeEnabled`, colors, `TitleText`, `CopyrightText`, `CompanyNameText`, and the layout fields `MicrositeLogoPosition`, `MicrositeLogoSize`, `MicrositeTitlePosition`, `MicrositeCaptionText`, `MicrositeDownloadButtonStyle`, `MicrositeShareIconSize`, `MicrositeFooterVisible`, `MicrositeMediaFrameVisible`) are shared by all your apps. For a single event with different branding, use the event's `EventMicroSite*` settings instead (see *Per-event share page branding* above).
- **Colors:** a hex string `#RRGGBB` for a solid color, or an object `{color1, color2, color3, fillType: Solid|Gradient, gradientType: Linear|Radial, lineerGradientAngle}` for a gradient. `null` clears a color or text.
- `update_white_label` takes the changes as `settings: {field: value}` (also accepted as `fields`); a call with neither returns `invalid_request`.
- Needs a plan that includes white label (`403 white_label_not_allowed` otherwise).
- **Images:** `WebsiteLogo`, `BackgroundMedia`, `AppLogo` and `AppSquareLogo` take an `imageId` from `upload_image` / `create_image_upload_link` (`BackgroundMedia` also takes a video `mediaId` from `upload_media`); `null` removes the image. Only files of your own account can be used. `get_white_label` returns them as type `media`: `{id, type: image|video, url}`.
- The custom domain is changed in the app, not through the API.
- Apps pick up the change within about **5 minutes**.

How the remote control tools work:

- **Find the booth:** `list_remote_booths` lists your booths open for remote control (one row per booth and event) with `online`, `operatorEnabled` and the current screen.
- **Read the screen first:** `get_remote_booth` returns what the booth shows right now: `actions` (`role: guest` = an on-screen button, `role: operator` = pause, resume, run…), `choices`, form `fields` with their allowed options, `mediaRequest` when it waits for a photo or video, a `countdown`, the `shareUrl` when there is one, `operatorPanels` and its `stateVersion`. `operatorPanels` are live status lines only the operator sees, independent of the screen (for example a Drawing Robot's *Robot 2 – Waiting for paper*): `id`, `title`, `status`, `progress` (0–100 or null) and their own operator `actions`, which you run with `send_remote_command` like any other action. `screenIsLive: false` means the booth is offline and this is the last screen it reported.
- **Act on it:** `send_remote_command` runs one action from that screen as the operator and returns the screen after it settles. For a choice use `actionId: "choice"` with `choiceId`; for a form use `actionId: "submitFields"` with `fields`. Pass the `stateVersion` you read: if the screen changed in the meantime, the command isn't sent and you get `stale_state` with the current screen. An action, choice or field that isn't on the screen is rejected before anything is sent, with a message listing what is valid.
- **Send media:** when the screen has a `mediaRequest` (for example after the `start_upload` action), `upload_remote_media` sends a photo or video by public `https` url or as base64, with its file extension (`.jpg`, `.png`, `.heic`, `.webp`, `.mp4`, `.mov`). Photos up to 50 MB, videos up to 250 MB. The booth uses it like a capture; the reply has `mediaId` (the stored file; the same content returns the same id), `sessionId` and the booth's next screen.
- **Follow the session:** the screen and each `list_remote_booths` row carry `sessionId`, the running booth session (`null` on the welcome screen and until the booth first syncs the session, usually within a few seconds). Pass it to `get_session` to follow the session while it runs (`status: "in_progress"`) and to get the result photos and videos when it completes. With older booth app versions that don't fill `sessionId`, the last segment of the `shareUrl` shown at the end is the session id.
- **Requirements:** only the account that runs the booth can control it (organization members can't). Operator control must be on for the event (`403 operator_disabled` otherwise). In Photo Booth you can turn it on through the API: `update_event_settings` with `RemoteOperatorControlEnabled: true` (also `RemoteGuestControlEnabled` for guests running their own session from their phone, `RemoteSharedUploadEnabled` for one shared upload QR); after the booth syncs, `list_remote_booths` shows `operatorEnabled: true`. It can also be turned on in the booth app under *Settings > Run > Remote Control > Operator control*, with the event selected. The booth must be online and connected to the live service (`409 booth_offline` otherwise; a booth running a test build shows as offline).
- **Missing fields:** fields whose value is `null` are left out of the JSON (for example `sessionId` or `eventName`); treat a missing field as `null`.
How Remote Admin works (setting up a signed-in device from scratch, before any event is selected):

- **Turn it on first:** Remote Admin is off by default. The account owner turns it on at [activationking.com/dashboard/user-settings](https://activationking.com/dashboard/user-settings) (`403 remote_admin_disabled` otherwise). The device also needs a booth app version with Remote Admin support.
- **Find the device:** a signed-in device with Remote Admin on appears in `list_remote_booths` with `admin: true`, `deviceName`, `appVersion` and `adminEnabled`, even when no event is selected (`eventId` empty). Address it with its `boothId`.
- **Select an event:** `select_event` puts an event on the device: if the device doesn't have it yet, it is imported from the cloud first, then selected and synced. Typical flow: `create_event` → settings, AI effects and a template → `select_event` → wait until `screen.assetSync.ready` is true → `get_booth_screenshot` to check it visually → `run_app`.
- **Sync after changes:** `sync_booth` makes the device pick up changes now (`kind`: `event`, `templates`, `aiassets`, `whitelabel` or `all`), for example after `update_event_settings`.
- **Content ready?** The `screen` in `get_remote_booth`, `select_event` and `sync_booth` replies has `assetSync`: `eventId`, `ready`, `effectsReady` / `effectsTotal`, `templatesReady` / `templatesTotal`, `mediaPending` and `lastSyncCompletedAt`. `ready: false` means the event's effects, templates or media are still downloading; wait for `ready: true` before `run_app`. `assetSync: null` means the device app doesn't report it yet. While a sync or event selection is still running, `run_app` is refused with `409 sync_in_progress` (it would open with the old settings). To apply changes to a running app: `stop_app` → `sync_booth` → wait for `assetSync.ready` → `run_app`.
- **Long commands:** `select_event` and `sync_booth` wait about 50 seconds. `status: "pending"` means the device is still working: don't send the command again, read `get_remote_booth` later and look for the same `commandId` in `recentCommands` (the last 10 commands). Selecting the same event again while it is importing joins the running import.
- **See the screen:** `get_booth_screenshot` returns the device screen as an image (up to 1280 px) and its url (deleted after 72 hours). It also works during a guest session; every screenshot is written to the audit log.
- **Device logs:** `get_booth_logs` downloads the booth app's log file: `which` is `current` (default), `previous` (the file before the last rotation) or `startup-crash`; `tailLines` (default 200, max 2000) sets how many of the last lines come back as text. The reply also has a url to the full `.log.gz` (`data.url`, private storage, valid for 24 hours) with `logId`, `expiresAtUtc`, `originalBytes` and `truncated`. A missing file fails with `log_not_found`. Every request is written to the audit log. REST: `POST /v1/remote/booths/{boothId}/admin/logs` with `{"which":"current"}`. Needs a booth app version that supports it; older apps answer with an unknown action.
- **DSLR camera:** `get_camera_settings` reads the booth's DSLR: `data.camera` has `cameraName`, `cameraType`, `connected`, `batteryLevel`, `powerSource` and `settings` (`{key, value, options, readOnly}`: ISO, shutter speed, aperture, white balance...). A disconnected camera still answers with `connected: false`. `set_camera_settings` takes `values` (setting key → value, keys and allowed values from `get_camera_settings`, case-insensitive), for example `{"Iso": "400", "ShutterSpeed": "1/125"}`; the reply has `data.applied`, `data.rejected` (`{key, value, reason}`, including values the camera silently reverted) and the camera read back. Any rejected value makes the status `failed`, but the data is still filled. `take_test_photo` takes a photo and returns two images: the whole photo (up to 1280 px) and a full-resolution crop from the centre (up to 1024×1024) to judge focus and sharpness, plus `data.cloudId` and the settings at the moment of the shot; the photo is uploaded like any booth photo. A slow camera or upload may return `status: "pending"`: read `get_remote_booth` `recentCommands` (same `commandId`) instead of shooting again. All three work only on the Settings screens: while the guest flow runs they fail (call `stop_app` first). Products without a camera, photographer mode, Desktop Editing or a busy camera also fail with a `reason`. Needs a booth app version that supports it; older apps answer with an unknown action.
- **Run and stop:** `run_app` leaves the Settings screens and opens the guest flow for the selected event (apps without a guest flow answer `this app has no run mode`); it waits about 50 seconds like `select_event`. `stop_app` ends the guest flow and returns to Settings; a running guest session is ended, and a device already in Settings answers `done` with reason `already in settings`.
- **Settings pages:** `navigate` opens a Settings screen: `screen` is `settings.menu`, `settings.<page>` or `settings.<page>.<tab>` where the page has tabs (for example `settings.session.payments` opens Access & Payments); pages: (`dashboard`, `events`, `eventsettings`, `templates`, `glambot`, `screenDesign`, `aiassets`, `session`, `sharing`, `printsettings`, `remotecontrol`, `badgescanning`, `whitelabeling`, `devicesettings`, `usersettings`). An unknown screen fails and the result lists the screens the device knows. Check the result with `get_booth_screenshot`.
- **Languages:** `get_booth_language` reads the device's two languages: `operatorLanguage` (the Settings screens and operator panel, a device preference) and `guestLanguage` (the selected event's guest language; empty when no event is selected). `set_booth_language` changes one: `scope: operator` (any event) or `scope: guest` (the selected event); `language` is one of `en`, `tr`, `de`, `fr`, `es`, `it`, `pt`, `ro`, `pl`, `ru`, `cs`, `ja`, `ko`. For `guest`, `applyGuestTextDefaults` (default `true`) rewrites the event's translatable guest texts to the new language's defaults, like *change language* in the app's Texts tab (custom texts are replaced), then the event syncs; it needs a selected event and the guest flow stopped (`no_event` / `app_running`: call `stop_app` first). Other errors: `unsupported_language`, `invalid_scope`. Needs a booth app version that supports it; older apps answer with an unknown action.
- **Admin screen actions:** on a Remote Admin device, `send_remote_command` goes to the admin channel: the actions, choices and fields of the Settings screen read with `get_remote_booth` (`admin.navigate`, `admin.runApp` and `admin.stopApp` also work there). Event settings are not edited on the device; use `update_event_settings`, then `sync_booth`.
- **Glambot robot:** `get_robot_status` reads the robot next to the booth without moving it (`robotConnected`, `robotType`, `robotIp`, `robotBusy`, `robotMovements`). `test_robot_movement` runs one movement once as a test: `movementId` `M1` (half circle), `M2` (zig zag), `M3` (circle) or `M4` (zoom in) for Dobot / Kuka, or `table:<id>` for a Fairino FR5 table movement (listed by `get_robot_status`). **The robot arm moves physically:** make sure nobody is within its reach. It works only while the device is in the Settings screens (`app_running` otherwise: call `stop_app` first); other errors are `robot_not_connected`, `robot_busy`, `unknown_movement` and `no_robot`. It finishes when the movement is done (`durationMs`).
- **Requirements:** only the account signed in on the device can manage it. Another account's device returns `404 booth_not_found`, the same as a device that doesn't exist. The device must be online and connected to the live service (`409 booth_offline`). All Remote Admin commands are recorded in an audit log.

- The REST equivalents are under *Remote control* in the [OpenAPI](https://api.activationking.com/openapi/v1.json) (`/v1/remote/booths`, Remote Admin: `/v1/remote/booths/{boothId}/admin/select-event`, `/sync`, `/screenshot`, `/command`).

How the Glambot tools work:

- `get_glambot_movements` returns a Photo Booth event's four robot movements (Dobot / Kuka): `M1` half circle, `M2` zig zag, `M3` circle, `M4` zoom in. Each has `speed` (10–100 %), `jointOffsets` (6 axes in degrees, added to every point) and `waypoints` (`[{joints, speedJ, accJ, dwellMs}]`; `null` = the factory table). A Fairino FR5 uses its own movement table instead.
- `update_glambot_movement` changes one movement; only the fields you pass change. `waypoints` replaces all points (1–50; joints -360..360 degrees; `speedJ` / `accJ` 1–100 or `null`; `dwellMs` 0–60000); `resetWaypoints: true` goes back to the factory table. **The robot arm follows these points physically:** check its reach and the space around the booth. The booth picks up the change on its next sync; try it with `test_robot_movement` on a Remote Admin device.
- The robot type, robot IP addresses, movement labels and speeds are event settings in the Photo Booth catalog's *Glambot* group (`SelectedRobot`, `RobotIpAddress1`–`4`, `Glambot*Text`, `GlambotM1Speed`–`M4Speed`), changed with `update_event_settings`. A wrong robot type or IP means the booth can't connect to the robot.
- The REST equivalents are `GET /v1/events/{eventId}/glambot/movements` and `PATCH /v1/events/{eventId}/glambot/movements/{movementId}` in the [OpenAPI](https://api.activationking.com/openapi/v1.json).

How the Ops tools work:

- **Organization:** Ops tools take an `organizationId`. Call `get_account` to see which account you are signed in as (email, name) and the organizations you belong to.
- **Reference values:** phases, event and venue types, member ids, products and deal statuses come from `ops_reference_data`.
- **Sync from your CRM without duplicates:** pass `externalSource` + `externalId` (your system's id) to `ops_save_company` / `ops_save_job`. The first call creates the record; later calls with the same pair update it.
- **Partial updates:** only the fields you pass change.
- **New jobs open a deal automatically;** use `ops_update_deal` to set its status, currency and price lines.
- **Permissions** follow your role in the organization (for example, deals need Deal.View / Deal.Edit). The organization needs an Ops Calendar subscription; without one, Ops tools return an error.
- **Write tools are annotated** (`readOnlyHint` / `destructiveHint`), so MCP clients ask for confirmation before calling them.

How the Ops file tools work:

- **Categories:** `reels` (the after-event video), `setup`, `work`, `branding`, `frame`, `app-installer`, `other`. **Kinds:** `video`, `image`, `document`. Both are optional filters.
- **One job:** `ops_list_job_files` returns all files of a job (photos, videos, documents).
- **Everything that changed:** `ops_list_files` is a change feed across all jobs of the organization: files added, changed or removed (removed files carry `deletedAt`), oldest change first. Pass `since` to start from a time, then pass `nextCursor` back as `cursor` until it is `null`. Example: `ops_list_files(category: "reels", since: ...)` collects the new reels videos.
- **Download:** every file has a `downloadUrl` (CDN, supports Range requests). It doesn't expire (`downloadUrlExpiresAt` is `null`). Other fields: `name`, `mimeType`, `size`, `durationSeconds`, `width`, `height`, `uploadedAt`, `uploadedBy`, `note`, `sha256` (base64).
- **Upload:** `ops_upload_job_file` adds a file to a job from a public `https` url or as base64, with a `fileName` whose extension decides the type, plus optional `category` and `note`. `branding`, `frame` and `app-installer` also need `productLineId`: the `lineId` of the product in the job's `products` list (`ops_get_job`), not a deal line id. Documents can only be uploaded as `branding`, `frame` or `app-installer`, and `app-installer` accepts only `.zip`, `.msix` and `.dmg`. Limits: photos 50 MB, videos 250 MB, documents 100 MB. Uploads aren't idempotent: calling it twice adds the file twice.
- The REST equivalents are under *Ops* in the [OpenAPI](https://api.activationking.com/openapi/v1.json): `GET` and `POST /v1/ops/jobs/{id}/files`, `GET /v1/ops/files` (with the `X-Organization-Id` header).

## Security

- Connector sign-ins can be removed at any time by disconnecting the connector in your client.
- Treat your API key like a password. Never commit it, paste it into shared configs or put it in a prompt.
- Prefer environment variables (as in the examples above).
- If a key leaks, revoke it at [activationking.com/dashboard/api-keys](https://activationking.com/dashboard/api-keys) and create a new one.
- Review write actions (create, update, delete) before approving them in your client. AI effect tests (`test_ai_effect`) spend credits and ask for your approval of the price first. Driving a booth with `send_remote_command` or `upload_remote_media` can also make it run an AI step that spends credits.

## Support

- API reference: [api.activationking.com/docs](https://api.activationking.com/docs)
- Issues with this repository: open a GitHub issue.
- Account or data questions: contact ActivationKing support via [activationking.com](https://activationking.com).

## License

[MIT](LICENSE)
