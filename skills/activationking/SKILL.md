---
name: activationking
description: Use the ActivationKing MCP tools to read the user's events, guest sessions, stats and credits, to create events and build their AI effects (upload a template or reference photo, write the prompt, test it, set the cover), print layouts (templates with frames, background removal), face swap galleries and AI videos, music playlist and guest survey, Spin Wheel slices and prizes, to read or change event settings (kiosk screen texts, colors, timings, AI and sharing options) and white label branding, to remote-control a running booth (start, pause, resume, pick choices, fill forms, send it a photo or video), to set up a signed-in device with Remote Admin (select an event on it, sync it, run or stop the app, open a Settings screen, take a screenshot), to read or write Ops Calendar companies, event jobs and deals (for example importing a deal from a CRM as an Ops job), and to list, download or upload a job's files (reels / after-event videos, setup photos, branding, documents). Use when the user mentions ActivationKing, their events or sessions, creating an event, AI effects, effect templates or prompts, testing an effect, AI credits, event or kiosk settings, white label or branding, controlling or driving a booth remotely, Ops Calendar, or wants to push jobs, clients or deals into Ops, or get or attach Ops job files.
---

# ActivationKing

The `activationking` MCP server exposes the user's own ActivationKing data. Full tool reference: https://api.activationking.com/llms-full.txt

## Start here

1. Call `get_account` first. It returns which account the user is signed in as (email, name), account totals and the **organizations** the user belongs to. If the email is not the account the user expects, ask them to reconnect with the right account before changing anything. Every `ops_*` tool needs an `organizationId` from this list.
   - If the user belongs to several organizations and hasn't said which one, ask.
2. For any Ops write, call `ops_reference_data` (for that organization) to get valid phase slugs, event and venue types, member ids (`responsibleUserIds`), product ids and deal status ids. Never invent these values.

## Reading

- Events: `list_events` (newest first; pass `nextCursor` back as `cursor` to page), `get_event`, `get_event_stats`.
- Guest visits: `list_event_sessions`, `get_session` (with result photo/video links and `payment`: `paymentMethod` qr/card/accessCode, `sessionPricePaid`, `printPaidCount`, `printSpentCount`).
- Account-wide settings (Remote Admin on/off, prints per free-use code, whether a code is set): `get_account_settings` (read-only; the owner changes them at https://activationking.com/dashboard/user-settings; the code itself is never shown).
- Credits: `get_credit_balance`.
- AI effects: `list_event_ai_effects`, `get_ai_effect`, `get_ai_effect_models`, `get_default_test_image`; see *Events and AI effects* below.
- Ops: `ops_list_companies`, `ops_get_company`, `ops_list_jobs` (optional `from`/`to` in UTC), `ops_get_job`, `ops_get_deal`.
- Ops files: `ops_list_job_files` (one job) and `ops_list_files` (change feed across all jobs); see *Ops files* below.

## Events and AI effects

Typical flow when the user wants to prepare an event with their own effect:

1. `create_event(name, app?, includeDefaults?)` (**confirm first**). The event starts with the user's default settings (Photo Booth: Photo capture on if no capture mode is set) and **no AI content**. Pass `includeDefaults: true` only if the user wants the ActivationKing ready-made AI content (dozens of AI effects, AI motions, video effects, the default face swap gallery); `defaultsAdded` says what was added. **It has no templates**: step 9 is required before any guest session.
2. To add existing effects (the user's own or ActivationKing library effects) use `add_ai_effect_to_event`. `remove_event_ai_effects(eventId, effectIds | allDefaults: true)` (**confirm first**) takes effects off an event, e.g. an older event or one created with `includeDefaults`; only the links are removed, the effects aren't deleted.
3. Get the template / reference images as `imageId`s:
   - A public `https` url or base64 you already have: `upload_image` (JPG, PNG, HEIC, WebP, up to 30 MB; local or private-network urls are refused). Base64 is heavy in a conversation (a photo becomes tens of kilobytes of text); if the file is local and you can make HTTP requests, prefer `create_image_upload_link` and POST the file to `uploadUrl` as multipart form data with a `file` field yourself, then call `get_image_upload`.
   - A photo attached in the chat or on the user's device that you can't pass as url/base64: `create_image_upload_link`, show the user `uploadUrl` (one-time, 60 minutes), ask them to say when it's done, then `get_image_upload(uploadId)` until `status: "done"` gives `imageId`. Don't poll in a tight loop; `expired` means create a new link.
4. `create_ai_effect(name, prompt, referenceImageIds, eventId)` (**confirm first**). Check `get_ai_effect_models` if the user cares about cost or speed: show `credits` (per guest photo at the event) and `testCredits`; default model is NanoBananaV21 1K. Never invent a `provider` / `quality`. Nano Banana 3 (`NanoBananaV3`, `Quality1K` to `Quality8K`) keeps faces best but is slower and costs more; suggest it when identity matters or for large prints (8K), and show its credits first. `faceSwapEnabled: true` puts the guest's face onto the AI result after the effect (no extra credits, ~15 s longer); also settable with `update_ai_effect`.
5. `test_ai_effect(effectId, testImageId?, aspectRatio?, faceSwap?)` (`faceSwap` true/false applies to this test only, for comparing with and without; same credits) **spends credits (real money), in two steps**: call it first **without** `confirmCredits`; nothing is generated and you get `confirmation_required` with the price and the balance. Show both to the user and ask. Only after the user agrees, call again with `confirmCredits` = that price. Never fill `confirmCredits` yourself without the user's answer; a failed test is refunded. Pass the ratio the template will print: `2:3` for the default 4x6 portrait print (`3:2` for 6x4, `1:1`, `9:16`...); empty uses the test photo's ratio. Without `testImageId` the account's default test photo is used; if `get_default_test_image` has none, ask the user for a guest-like photo (step 3) and pass it, or save it with `set_default_test_image` if they want it as the default (it is shared with the app).
6. `get_ai_effect_test_result(jobId)`: waits up to ~25 s; `running` means call it again. On `succeeded` the result image is in the reply: show it and ask whether to keep the effect or change the prompt. On `failed` tell the user the `message`.
7. To refine: `update_ai_effect` (only the given fields change; `referenceImageIds` replaces the whole list), then test again. Don't run tests in a loop without the user looking at each result.
8. When the user approves a result: `set_ai_effect_cover(effectId, imageId of the result, fromTest: true)`. Until a cover is set, the first reference image is the cover (`coverSource: reference`).
9. `create_template(eventId, content, outputSize?, poseCount?, overlayImageId?, name?, backgroundColor?)` (**confirm first**): `content` `aieffect` for AI effect results, `capture` for plain photos, `faceswap`; `outputSize` default `4x6` (others: `6x4`, `2x6` strip, `6x2`, `5x7`, `7x5`, `6x8`, `8x6`, `1x1`, `4x7`, `9x16`, `16x9`); `poseCount` 1-4 (1 fills the page). A frame is a full-page transparent PNG: upload it (step 3) and pass `overlayImageId`, or change it later with `set_template_overlay` (`imageId: null` removes it). Check the result with `list_templates` / `get_template`. `remove_template_from_event` (**confirm first**) only unlinks the template; never leave an event the user will run without a template.
   - Frame with a transparent window: pass `photoArea` `{x, y, width, height}` (canvas pixels; 4x6 = 1200x1800) matching the window, or fix it later with `set_template_layer(templateId, layerId, x, y, width, height)` (layer ids from `get_template`).
   - Background removal: `content: removebg` + `backgroundImageId` (a full-page scene behind the guest).
10. Rename or change the motto with `update_event` (**confirm first**). `delete_event` only when the user clearly asked to delete **this** event: confirm, then pass `confirmName` = the event's exact current name.

Face swap and AI video content:

- Face swap gallery = scene images whose faces are replaced by the guest's. Read with `list_face_swap_galleries` / `get_face_swap_gallery`. New gallery: `create_face_swap_gallery(name)` → upload scene images (step 3) → `add_face_swap_target(galleryId, imageId)` for each (`no_face` = no face found in that image) → `add_face_swap_gallery_to_event(eventId, galleryId)`. Check with `list_event_face_swap_galleries`. Removing a scene or a gallery from an event keeps the image / gallery.
- AI video: `list_ai_video_library(kind)` with `kind` `aimotion` (video from the guest's photo) or `videotoaivideo` (from the guest's video), then `add_ai_video_to_event(eventId, kind, id)`; `list_event_ai_videos` / `remove_ai_video_from_event` manage the list. These charge credits when guests use them on the booth.
- Confirm every write here first.

Writing the prompt:

- The model always receives the **guest's photo as the first image**, then `referenceImageIds` in the given order. Refer to them that way, e.g. *"Use the template in the second image exactly as it is. Replace the person in it with the person in the first image, keeping their face and identity."*
- Write it in English. Say what must stay the same (layout, text, logos, colors of the template) and what changes (the person, pose, outfit...).
- ActivationKing library effects (`isLibraryDefault: true`) are read-only (`403 read_only_effect`): to change one, create your own effect instead.
- The kiosk picks up new or changed effects on its next sync.

## Event settings

- Call `get_settings_catalog` (with the event's app, e.g. `com.activationking.photobooth`; default Photo Booth; optional `group` such as `Payment`, `Colors`, `Microsite` to narrow it) before any change. Use only keys from the catalog and values of the catalog type and range; never guess a key from its name.
- Read the current values with `get_event_settings` (`isSet: false` = the kiosk uses the default) and show the user the old and new value of each key before writing.
- **Confirm before `update_event_settings`.** Pass only the keys to change; `null` resets a key to its default. If any value is invalid the whole call is rejected (`invalid_setting`) and nothing is saved: fix the value and resend.
- `settings_not_supported`: the event's app has no settings catalog yet (Photo Booth and Spin Wheel have one).

## Spin Wheel

- New wheel event: `create_event(name, app: "com.activationking.spinwheel")` (**confirm**) → `set_wheel_slices(eventId, slices)` (**confirm**; 4-12 slices in wheel order, the event has no saved list until then) → `get_settings_catalog(app: "com.activationking.spinwheel")` + `update_event_settings` for the wheel model, colors, button, layout, texts and rules.
- Read the wheel with `list_wheel_slices` before changing it. Slice fields: `label` (max 30 chars, `|` = line break), `weight` (relative chance, >= 1), `code`, `stock` (0 = unlimited), `noPrize` (try again), `value`, `color` (`#RRGGBB`, null = palette), `imageId`, `vouchers` (`[{shop, offer, code, stock}]`).
- `set_wheel_slices` replaces the whole wheel: include existing slices with their `id` to keep their voucher counts and images; left-out slices are deleted with their images. For one change prefer `update_wheel_slice` (only given fields change; `color: ""` = palette, `imageId: ""` = no image) or `add_wheel_slice`. `remove_wheel_slice` (**confirm**) keeps at least 4 slices.
- Email check before spinning: `SwIdentityValidation` (QR + email code), `SwIdentityRepeatPolicy` (`allow` / `noprize` / `block` for a repeated email), `SwIdentityIdleSeconds`, `Identity*` texts. Text outline: `UIColorsTextOutlineWidth` / `UIColorsTextOutlineColor`.
- Useful Spin Wheel settings (read the catalog for the full list and ranges): `SwWinRate` (target win %, sets no-prize slice weights automatically), `SwDailyStockDays` + `SwDailyStockStart` (yyyy-MM-dd; spreads prize stock over event days), `SwSkipCta`, `SwWheelButtonHidden`, `SwWheelIconPlacement` (`inner`/`outer`), `SwWheelHubImage` (file), `SwWheelSliceLabelColor2`, `WinCloseButton`, `WinTicketId` / `WinTicketIdEnabled`.
- Changing `SwWheelModel` (`gala`, `minimal`, `neon`, `carnival`, `marquee`, `festival`) resets custom wheel colors to the model's defaults: warn the user, and set colors in the same request if they want to keep them.
- The kiosk applies the change on its next sync, not instantly.
- `file` settings (screen backgrounds, logo, watermark, music): read their group and description in the catalog to pick the right one, upload the file first and pass its media id (or `{fileId, enabled}`).
- Payment (Photo Booth): `QrPaymentActive` (`Enable`/`Disable`, QR online payment), `FeaturePricingOption` (`PrintDownload`, `PrintOnly`, `DownloadOnly`: what is paid for), `PricingTimingOption` (`AtStartScreen`, `AtSharingScreen`, `AfterSharingScreen`: when). Combine with `AccessCodeEnabled` for paid sessions with a free-use code. Read the current values first and **confirm**: these change whether guests are charged. The number of prints per code is an account setting on activationking.com, not in the API.
- `AccessCodeEnabled` (Photo Booth, payment): shows *Enter code* on the payment screen; the account's 4-digit code makes print and download free. The code is set only in the account settings on activationking.com; you can't read or write it, so tell the user where to set it.
- Photo Booth colors: `UIColorsTheme` (`purple-dream`, `ocean-breeze`, `sunset-glow`, `dark-mode`, `minimal-light`, `custom`) sets the six guest-screen colors at once; colors passed in the same request win, `custom` changes nothing. To restyle, set the theme first, then adjust single colors such as `UIColorsButtonBG` (session button fill/border, solid or gradient). Spin Wheel has no `UIColorsTheme`; use its wheel model and colors. Text outline: `UIColorsTextOutlineWidth` (0-10 px, 0 = off) + `UIColorsTextOutlineColor` (which theme color: `background`, `primary`, `secondary`, `buttonBG`, `buttonText`, `countdown`).
- One event's share page with its own branding (e.g. a second brand on the same account): `update_event_settings` with `EventWhiteLabelOverrideEnabled: true` and the `EventMicroSite*` settings (background, main/secondary text, button background/text, QR panel, countdown colors; title, company name, copyright texts). This does not change the account's white label.
- Session music: `set_session_playlist(eventId, tracks, mode)` with `tracks` = `{audioId, name, durationSeconds}` in play order; it replaces the whole list, an empty list turns it off. Survey / lead form: `set_survey_form(eventId, fields?, timing?, enabled?)`; `fields` replaces all fields (`type` Name, Email, Phone, Text, Multiple or Options; Multiple/Options need at least 2 `options`); title and subtitle are the `LeadCaptureTitle` / `SurveySubtitle` settings. **Confirm both first.**

## White label

- `get_white_label` / `update_white_label` take an optional `app` (default `com.activationking.photobooth`). `Enabled`, `AppName` and `HidePromoSections` are per app; `MicrositeEnabled`, the colors and the texts are shared by all of the user's apps, so say so when changing them; if the user wants it for one event only, use the event's `EventMicroSite*` settings instead.
- **Confirm before `update_white_label`**, listing old and new values. Pass only the fields to change.
- Colors: `"#RRGGBB"` for solid, or `{color1, color2, color3, fillType: "Solid"|"Gradient", gradientType: "Linear"|"Radial", lineerGradientAngle}`. `null` clears a color or text.
- Logos and background: `WebsiteLogo`, `BackgroundMedia` (image or video), `AppLogo`, `AppSquareLogo`. Upload the file first (`upload_image` / `create_image_upload_link`) and pass its `imageId` (or a video id for `BackgroundMedia`); `null` removes it. `get_white_label` shows them as `{id, type, url}`; show the user the current image before replacing it, and **confirm**.
- The custom domain can't be changed through the API; tell the user to change it in the app.
- `403 white_label_not_allowed`: the user's plan doesn't include white label. Apps pick up changes within about 5 minutes.

## Remote control (driving a live booth)

- Fields whose value is `null` are left out of the replies (e.g. `sessionId`, `eventName`, `screenKey`): treat a missing field as `null`, not as an error.
- `list_remote_booths` lists the booths open for remote control (one row per booth and event): `online`, `operatorEnabled`, current `screenKey` / `screenTitle`. `eventName` can be missing; use `eventId` with `get_event` to name the event for the user.
- Only the account that runs the booth can control it. `operatorEnabled: false` means operator control is off for that event (`403 operator_disabled`). In Photo Booth it can be turned on with `update_event_settings` `RemoteOperatorControlEnabled: true` (**confirm first**; related: `RemoteGuestControlEnabled`, `RemoteSharedUploadEnabled`); the booth applies it after its sync, then `operatorEnabled` becomes true. It can also be turned on in the booth app under Settings > Run > Remote Control > Operator control, with the event selected. `online: false` means commands and uploads fail with `409 booth_offline`; this also covers a booth app connected to another environment (for example a test build). Don't retry either; tell the user.
- **Credits:** an action or uploaded photo can make the booth run an AI effect, face swap or AI video, which spends credits (real money). Don't drive a guest session to an AI step without the user's explicit permission.
- **Always call `get_remote_booth` right before `send_remote_command`** and use only an action id, choice id or field option from that screen; never guess one. `screenIsLive: false` means the booth is offline and the screen is the last one it reported.
- Actions with `role: guest` press an on-screen button for the guest; `role: operator` are operator controls (pause, resume, run...). An action with a `url` is a link, not a command.
- `screen.operatorPanels` (may be null) are live operator-only status lines independent of the guest screen, e.g. a Drawing Robot's `Robot 2 - Waiting for paper` with `status` and `progress` (0-100 or null). Report them when the user asks how the booth is doing. Their `actions` are run with `send_remote_command` using the panel action's `id` as `actionId` (same `stateVersion` rule).
- `send_remote_command`: `actionId` from the screen; for a choice `actionId: "choice"` + `choiceId`; for a form `actionId: "submitFields"` + `fields` (`{fieldId: value}`, option fields must use one of the field's options). **Always pass `stateVersion`** from the screen you read: if the screen changed in the meantime the command is not sent and you get `accepted: false`, `stale_state` and the current screen; decide again from that screen. It returns `{accepted, reason, screen}`, where `screen` is the booth's settled screen after the action; show it to the user.
- If the choices have no labels, don't pick one yourself: tell the user and let them choose by number or on the booth.
- **Confirm before a command that starts, stops or changes a guest's session** (run, pause, a guest button) when a guest may be using the booth. Commands are not idempotent: don't resend a command just because the reply was slow; read the screen first.
- Errors before sending (nothing reaches the booth): `action_not_available` (lists the actions on the screen), `invalid_choice` (lists valid choice ids), `invalid_fields` (says which field and why). Booth rejections (`accepted: false`): `stale_state`, `action_not_available`, `not_allowed_for_role`, `screen_not_remotable` (the booth is paused; only operator actions work), `invalid_fields`.
- **Follow a session with `sessionId`:** the screen (and each `list_remote_booths` row) has `sessionId`, the running booth session. It is `null` on the welcome screen and until the booth first syncs the session (usually a few seconds), then set. Call `get_session` with it to follow the session while it runs (`status: "in_progress"`, the media so far) and to get the result photos/videos (`media`, `coverImageUrl`) once it is `completed`. `completed` is reported only once the result media is uploaded; a session the booth finished but whose result never uploads stays `in_progress` for 10 minutes after its last change, then shows `completed`. A session abandoned on the booth before it finished (e.g. with `back`) stays `in_progress`; don't wait on it. Older booth app versions don't fill `sessionId`; there, the last path segment of the `shareUrl` (`https://v3.activationshare.com/m/<sessionId>`) shown at the end is the session id.
- `upload_remote_media` only works while the screen has a `mediaRequest` (e.g. after the `start_upload` action); check `mediaRequest.kind` (image or video), `total` / `received` and `maxVideoSeconds` (null for photos). Pass a public `https` url or base64 data plus `fileExtension` (`.jpg`, `.png`, `.heic`, `.webp`, `.mp4`, `.mov`); photos up to 50 MB, videos up to 250 MB. Local or private-network urls are refused. The reply has `mediaId` (the stored file: uploading the same content again in the same account returns the same id; `cloudId` is the same value under its old name, not a session id), `sessionId` (the session it went to, when known) and the booth's settled `screen` after it received the file.

## Remote Admin (setting up a device)

- Remote Admin lets the account owner manage a **signed-in device even before an event is selected**: put an event on it, make it sync, look at its screen, open Settings pages, run or stop the app. It is off by default; if a tool returns `403 remote_admin_disabled`, tell the user to turn it on at https://activationking.com/dashboard/user-settings. Don't try to work around it with operator commands.
- Find the device with `list_remote_booths`: Remote Admin devices have `admin: true`, `deviceName`, `appVersion`, `adminEnabled` and may have no `eventId`. If there are several, ask the user which one by `deviceName`.
- Setting up an event end to end: `create_event` (confirm) → `update_event_settings` / AI effect tools → `create_template` → `select_event(boothId, eventId)` (confirm) → read `get_remote_booth` until `screen.assetSync.ready` is true (`effectsReady`/`effectsTotal`, `templatesReady`/`templatesTotal`, `mediaPending` show progress; `null` = this device version doesn't report it, then rely on the screenshot) → `get_booth_screenshot` and show it to the user → `run_app` when the user says so. Don't start the app while `ready` is false: guests would get missing effects or templates. Don't poll in a tight loop. `run_app` returns `409 sync_in_progress` while a sync or event selection is still running: wait, don't resend it right away. To apply new settings to a running app: `stop_app` (confirm) → `sync_booth` → `assetSync.ready` → `run_app`. After later setting changes call `sync_booth` (`kind`: `event`, `templates`, `aiassets`, `whitelabel`, `all`).
- **`select_event`, `sync_booth` and `run_app` can take minutes.** They wait about 50 s; `status: "pending"` is not a failure. Do **not** send them again: read `get_remote_booth` later and find the same `commandId` in `recentCommands` (`done` / `failed` with `data`). Selecting the same event again only joins the running import.
- `get_booth_screenshot` returns the image itself plus a url (deleted after 72 h). It may show a guest's photo during a session; screenshots are recorded in an audit log, so take them only when they help the user, not in a loop.
- `run_app` opens the guest flow for the selected event (`this app has no run mode` on apps without one). `stop_app` returns the device to Settings and **ends a running guest session**; `already in settings` means nothing had to change.
- `navigate` opens a Settings screen: `screen` = `settings.menu`, `settings.<page>` or `settings.<page>.<tab>` (where supported, e.g. `settings.session.payments`); pages: (`dashboard`, `events`, `eventsettings`, `templates`, `glambot`, `screenDesign`, `aiassets`, `session`, `sharing`, `printsettings`, `remotecontrol`, `badgescanning`, `whitelabeling`, `devicesettings`, `usersettings`). An unknown screen fails and lists the screens the device knows; follow with `get_booth_screenshot`.
- For the actions/choices/fields of a Settings screen, read `get_remote_booth` and use `send_remote_command` (admin channel on a Remote Admin device). **Confirm `run_app`, `stop_app` and `select_event` first**: they change what the device shows, possibly in front of guests. Event settings are changed with `update_event_settings`, not on the device.
- Only the account signed in on the device can manage it; another account's device is `404 booth_not_found` (same as a missing device). Don't guess other booth ids.

## Writing to Ops Calendar

- **Confirm before every write.** Summarize exactly what will be created, changed or deleted (organization, record, fields) and wait for the user's approval. Deletes are permanent: `ops_delete_job` also removes the job's deal, equipment assignments and comments.
- **Importing from another system (CRM, spreadsheet):** always pass `externalSource` (a stable name for the system, e.g. `"hubspot"`) and `externalId` (that system's record id) to `ops_save_company` and `ops_save_job`. Re-running the import then updates the same record instead of creating duplicates.
- Without `externalSource`/`externalId`: pass `companyId`/`jobId` to update an existing record; omitting both creates a new one. Check with `ops_list_companies` / `ops_list_jobs` before creating, to avoid duplicates.
- Only the fields you pass change. Don't send fields the user didn't ask to change.
- A new job opens a deal automatically. Set its status, currency and price lines with `ops_update_deal`. Passing `lines` **replaces all lines**, so read the deal with `ops_get_deal` first and send the full intended list.
- A company that is used by a job can't be deleted; archive it with `ops_save_company` (`isArchived: true`) instead.
- Times are UTC.

## Ops files

- Categories: `reels` (the after-event video; "after movie" in Ops), `setup`, `work`, `branding`, `frame`, `app-installer`, `other`. Kinds: `video`, `image`, `document`. Use them as filters; don't invent other values.
- `ops_list_job_files(organizationId, jobId, category?, kind?)`: every file of one job.
- `ops_list_files(organizationId, since?, category?, kind?, cursor?, limit?)`: files added, changed or removed across all jobs, oldest change first. Removed files have `deletedAt`; don't offer them for download. Pass `nextCursor` back as `cursor` until it is `null`, and don't fetch more pages than the user needs. For "the reels videos since X" use `category: "reels"` with `since`.
- Each file has `downloadUrl` (CDN, Range requests, doesn't expire), `name`, `mimeType`, `size`, `durationSeconds`, `width`, `height`, `uploadedAt`, `uploadedBy`, `note`, `sha256`. Give the user the `downloadUrl`; don't download large videos into the conversation.
- `ops_upload_job_file` writes: **confirm first** (organization, job, file, category). Pass a public `https` url or base64 data, and `fileName` with the right extension (it decides the type); optional `category`, `note`. `branding`, `frame` and `app-installer` need `productLineId` = `products[].lineId` from `ops_get_job` (not a deal line's id); ask the user which product if the job has several. Documents are accepted only as `branding`, `frame` or `app-installer` (other categories return 400); `app-installer` takes only `.zip`, `.msix`, `.dmg`. Limits: photos 50 MB, videos 250 MB, documents 100 MB. Not idempotent: don't resend after a slow reply; list the job's files first to see whether it arrived.

## Errors

- `401` / missing key / the server shows as failed: the API key is missing, mistyped or revoked. With the Claude Code plugin the user fixes it with `/plugin configure activationking@activationking`; with other clients, in the client's MCP config (usually the `ACTIVATIONKING_API_KEY` environment variable). Keys are created at https://activationking.com/dashboard/api-keys.
- `confirmation_required` (from `test_ai_effect` without `confirmCredits`): not a failure; it carries the price and the balance. Ask the user, then call again with `confirmCredits` = that price.
- `400 invalid_setting`: a key or value doesn't match the settings catalog / white label fields; nothing was saved.
- `400 settings_not_supported`: the event's app has no settings catalog.
- `403 operator_disabled`: operator control is off for the booth's event.
- `403 remote_admin_disabled`: Remote Admin is off for the account; the user turns it on at https://activationking.com/dashboard/user-settings.
- `404 booth_not_found`: no such device on this account (another account's device looks the same).
- `409 sync_in_progress` (from `run_app`): a sync or event selection is still running on the device; wait for it (`assetSync.ready`), then try again.
- `409 booth_offline` / `booth_moved` / `not_waiting_for_media`: the booth is offline (or connected to another environment, such as a test build), moved to another event, or isn't asking for media; read the booth again.
- `504 booth_timeout` / `502 booth_unreachable`: the booth didn't answer in time. Read the screen before trying again; the command may have run. If the screen (`stateVersion`) didn't change and a second try also times out, stop and tell the user the booth isn't responding (check that the app is open, on the current release and connected to the live service; an old `lastUpdatedAt` is a hint) instead of retrying.
- `403 read_only_effect`: an ActivationKing library effect can't be changed; create the user's own effect instead.
- `400 invalid_request` / `invalid_cursor` (Ops files): a parameter is wrong or the cursor is no longer valid; start the feed again from `since`.
- `400 invalid_file` / `wrong_media_type` / `upload_rejected`, `502 upload_failed`: the media file couldn't be used (no url or base64, bad url, content isn't a valid image or video, wrong type for the request, too large).
- `400 action_not_available` / `invalid_choice` / `invalid_fields`: the command doesn't match the current screen; the message lists what is valid. Read the screen and pick from it.
- `402`: no active subscription for the feature (e.g. the organization has no Ops Calendar subscription).
- `403 white_label_not_allowed`: the plan doesn't include white label.
- `403`: the user's role in that organization lacks the permission (e.g. Deal.View, Deal.Edit, Jobs.Create, Crm.EditBilling). Tell the user which permission is missing; don't retry.
- `409 in_use`: the company is used by a job (see archiving above).
- `409 conflict`: the record changed at the same time; read it again and retry once.
- `429`: rate limit (300 requests/min per key). Wait for the `Retry-After` seconds and avoid fetching more pages than needed.

Never print, log or ask the user to paste the API key into the conversation.
