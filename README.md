#----------------------------------------#
#YouTube: filter out upcoming videos and streams
www.youtube.com##ytd-browse ytd-grid-video-renderer:has(ytd-thumbnail-overlay-time-status-renderer[overlay-style="UPCOMING"])
www.youtube.com##ytd-browse ytd-rich-item-renderer:has(ytd-thumbnail-overlay-time-status-renderer[overlay-style="UPCOMING"])
www.youtube.com##ytd-browse[page-subtype="subscriptions"] ytd-video-renderer ytd-thumbnail-overlay-time-status-renderer[overlay-style="UPCOMING"]:upward(ytd-item-section-renderer)
youtube.com##ytd-rich-grid-row, #contents.ytd-rich-grid-row:style(display:contents !important;)
! Netflix - Hide Games
www.netflix.com##.billboard-row-games
!YouTube Annoyances (recommendations)
youtube.com##.section-list > li:has(.shelf-title-cell > a[href="/feed/recommended"])
www.youtube.com##.ytp-ce-element-show
youtube.com##.ytd-shelf-renderer
youtube.com##.ytd-watch-next-secondary-results-renderer
#----------------------------------------#
! Title: Hide YouTube Shorts
! Description: Hide all traces of YouTube shorts videos on YouTube
! Version: 2026.4.29
! Last modified: 2026-04-29 19:49
! Expires: 2 weeks (update frequency)
! Homepage: https://github.com/gijsdev/ublock-hide-yt-shorts
! License: https://github.com/gijsdev/ublock-hide-yt-shorts/blob/master/LICENSE.md
! Hide all videos with the shorts indicator
www.youtube.com##ytd-thumbnail-overlay-time-status-renderer[overlay-style="SHORTS"]:upward(ytd-video-renderer)
! Remove generic shorts shelf except on history page
www.youtube.com##:matches-path(/^(?!\/feed\/history).*$/)ytd-reel-shelf-renderer
! Remove rich shelf shorts section
www.youtube.com##ytd-rich-shelf-renderer[is-shorts],ytd-rich-shelf-renderer[is-shorts]:upward(ytd-rich-section-renderer)
www.youtube.com##ytd-rich-item-renderer[rendered-from-rich-grid] ytm-shorts-lockup-view-model:upward(ytd-rich-item-renderer[rendered-from-rich-grid])
! Hide shorts button in sidebar
www.youtube.com##ytd-guide-entry-renderer:has(.ytd-guide-entry-renderer[title="Shorts"])
! Tablet resolution
www.youtube.com##ytd-mini-guide-entry-renderer:has(.ytd-mini-guide-entry-renderer[title="Shorts"])
! Hide shorts tab on channel pages
www.youtube.com##yt-tab-shape[tab-title="Shorts"]
! Hide shorts filter/category on top of homepage and search pages
www.youtube.com##yt-chip-cloud-chip-renderer:has(.ytChipShapeInactive:has-text(/^Shorts$/i))
! Hide shorts sections on search page
www.youtube.com##ytm-shorts-lockup-view-model-v2:upward(grid-shelf-view-model)
#----------------------------------------#
! YT Search - keep only videos (no shorts), channels and playlists
youtube.com##ytd-search ytd-item-section-renderer>#contents>:is(:not(ytd-video-renderer,ytd-channel-renderer,ytd-playlist-renderer,yt-lockup-view-model,yt-showing-results-for-renderer,[icon-name="promo-full-height:EMPTY_SEARCH"]),ytd-video-renderer:has([aria-label="Shorts"])),ytd-secondary-search-container-renderer
#----------------------------------------#
! Remove Auto-Dub
youtube.com##+js(json-edit, ..adaptiveFormats.*[?.audioTrack.isAutoDubbed])
youtube.com##+js(json-edit-xhr-response, ..adaptiveFormats.*[?.audioTrack.isAutoDubbed], propsToMatch, /youtubei)
youtube.com##+js(json-edit-fetch-response, ..adaptiveFormats.*[?.audioTrack.isAutoDubbed], propsToMatch, /youtubei)
youtube.com##+js(script, (function serverContract(), if("object"===typeof window.ytInitialPlayerResponse){window.ytInitialPlayerResponse=JSON.parse(JSON.stringify(window.ytInitialPlayerResponse));}(function serverContract(), sedCount, 1)
#----------------------------------------#
! ============================
! YouTube Top Nav Bar
! ============================
! always show normal YouTube logo, never that distracting doodleyoodle
www.youtube.com##ytd-topbar-logo-renderer > a > ytd-yoodle-renderer
www.youtube.com##ytd-topbar-logo-renderer > a > div:remove-attr(hidden)
! hide "Search with your voice" button
www.youtube.com###masthead #center #voice-search-button
! hide "+Create" button
www.youtube.com###masthead #end #buttons > ytd-button-renderer
! fix height issue with top navigation bar + remove frosted glass background effect
www.youtube.com#$##frosted-glass.with-chipbar.ytd-app {background: var(--yt-spec-base-background)!important;height: var(--ytd-toolbar-height)!important;}
www.youtube.com#$#ytd-feed-filter-chip-bar-renderer[frosted-glass-mode=with-chipbar] #chips-wrapper.ytd-feed-filter-chip-bar-renderer, ytd-masthead[frosted-glass-mode=without-chipbar] #background.ytd-masthead {background: var(--yt-spec-base-background)!important;}
! ============================
! YouTube Left Main Menu
! ============================
! hide "Shorts" menu item
www.youtube.com##ytd-guide-renderer ytd-guide-entry-renderer:has(a[title="Shorts"]), ytd-mini-guide-entry-renderer[aria-label="Shorts"]
! hide "Explore" menu section
www.youtube.com##ytd-guide-section-renderer:has(#guide-section-title:has-text(/Explore/))
! hide "More from YouTube" menu section
www.youtube.com##ytd-guide-section-renderer:has(#guide-section-title:has-text(/More from YouTube/))
! ============================
! YouTube Home Page
! ============================
! hide disruptive sections like "Shorts" or "Top News" on Home Page and Subscriptions Page
www.youtube.com##ytd-rich-section-renderer:has(#dismissible)
! hide "How is this recommendation?" tooltip below videos on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer #attached-survey
! hide videos I already watched in full (>=70%) on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(:is(#progress, yt-lockup-view-model .ytThumbnailOverlayProgressBarHostWatchedProgressBarSegment):matches-attr(style="/width: ([789][0-9]|100)%/"))
! hide old videos (1 year and older) on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(:is(.inline-metadata-item.ytd-video-meta-block, yt-lockup-view-model yt-content-metadata-view-model span):has-text(/ years? ago$/))
! hide videos with less than 2000 views on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(:is(.inline-metadata-item.ytd-video-meta-block, yt-lockup-view-model yt-content-metadata-view-model span):has-text(/^(\d{1,3} |No |1(\.\d)?K )views?$/))
! hide mixes on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(yt-collections-stack:has-text(/[\w\W]{1}/))
! hide small live streams (under 100 watching) on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(:is(.inline-metadata-item.ytd-video-meta-block, yt-lockup-view-model yt-content-metadata-view-model span):has-text(/^\d{1,2} watching?$/))
! hide all recorded live streams turned into videos ("Streamed 8 hours ago" etc.) on Home Page and Subscriptions Page
www.youtube.com##ytd-rich-item-renderer:has(:is(.inline-metadata-item.ytd-video-meta-block, yt-lockup-view-model yt-content-metadata-view-model span):has-text(/^Streamed/))
! hide garbage videos (less than 80% like ratio) on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(.ytrb-percentage:has-text(/^(?:[0-9]|[1-7][0-9])(\.[0-9]{1,2})?%$/))
! hide "Members only" videos on Home Page, Subscriptions Page and Channel Page
www.youtube.com##ytd-rich-item-renderer:has(.badge-style-type-members-only)
! hide "Premium" videos on Home Page, Subscriptions Page and Channel Page
www.youtube.com##ytd-rich-item-renderer:has(.badge[aria-label="Premium"])
! hide "Pay to watch" videos on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(.badge[aria-label="Pay to watch"])
! hide "Upcoming" videos on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-item-renderer:has(ytd-thumbnail-overlay-time-status-renderer[overlay-style="UPCOMING"])
! hide big yoodle banner on Home Page
www.youtube.com##[page-subtype="home"] #big-yoodle
! hide "how did you like this video" survey crap on Home Page
www.youtube.com##[page-subtype="home"] ytd-rich-section-renderer:has(ytd-inline-survey-renderer)
! remove badges like "Fundraiser" from videos anywhere a lockup-view-model is used (Home, Subscriptions, Video sidebar, etc.)
www.youtube.com##yt-lockup-view-model yt-content-metadata-view-model > div:nth-child(3):remove()
! set responsive grid layout on Home Page and Subscriptions Page, and fix item margins
www.youtube.com##ytd-rich-grid-renderer.ytd-two-column-browse-results-renderer:matches-media((max-width: 1500px)):style(--ytd-rich-grid-items-per-row: 3 !important;)
www.youtube.com##ytd-rich-grid-renderer.ytd-two-column-browse-results-renderer:matches-media((min-width: 1500px) and (max-width: 2000px)):style(--ytd-rich-grid-items-per-row: 4 !important;)
www.youtube.com##ytd-rich-grid-renderer.ytd-two-column-browse-results-renderer:matches-media((min-width: 2000px) and (max-width: 2500px)):style(--ytd-rich-grid-items-per-row: 5 !important;)
www.youtube.com##ytd-rich-grid-renderer.ytd-two-column-browse-results-renderer:matches-media((min-width: 2500px)):style(--ytd-rich-grid-items-per-row: 6 !important;)
www.youtube.com##ytd-rich-grid-renderer > #contents > ytd-rich-item-renderer[rendered-from-rich-grid]:remove-attr(is-in-first-column)
! ============================
! YouTube Subscriptions Page
! ============================
! hide upcoming videos on Subscriptions Page
www.youtube.com##[page-subtype="subscriptions"] ytd-rich-item-renderer:has(ytd-thumbnail-overlay-time-status-renderer[overlay-style="UPCOMING"])
! ============================
! YouTube Channel Page
! ============================
! Channel Page: Header & Tabs Menu
! hide big top banner on channel header
www.youtube.com##[page-subtype="channels"] #page-header-banner
! hide links ("example.com and 3 more links") on channel header
www.youtube.com##[page-subtype="channels"] yt-attribution-view-model
! hide "Join" button on channel header
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model .yt-flexible-actions-view-model-wiz__action:has(button-view-model:has-text(/^Join/))
! hide "Subscribe +" button on channel header
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model .yt-flexible-actions-view-model-wiz__action:has(yt-subscribe-plus-button-view-model)
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model .ytFlexibleActionsViewModelAction:has(>yt-subscribe-plus-button-view-model)
! fix existing "Subscribed" button (restore deleted button text)
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model yt-subscribe-button-view-model.yt-subscribe-button-view-model-wiz:style(width:auto !important;)
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model button.yt-spec-button-shape-next--icon-leading-trailing-no-text .yt-spec-button-shape-next__secondary-icon::before:style(display: block; content: "Subscribed"; margin-right: 6px;)
www.youtube.com##[page-subtype="channels"] yt-flexible-actions-view-model button.yt-spec-button-shape-next--icon-leading-trailing-no-text .yt-spec-button-shape-next__secondary-icon:style(display: flex; align-items: center; width: inherit;)
! Channel Page: Page Content
! hide "Shorts" section on channel home page
www.youtube.com##[page-subtype="channels"] ytd-section-list-renderer > #contents > ytd-item-section-renderer:has(ytd-reel-shelf-renderer)
! hide "Our Members" section on channel home page
www.youtube.com##[page-subtype="channels"] ytd-section-list-renderer > #contents > ytd-item-section-renderer:has(ytd-recognition-shelf-renderer)
! ============================
! YouTube Video Page
! ============================
! Video Page: Video Player
! reenable the possibility to scroll down the page when the player is in fullscreen
www.youtube.com##[deprecate-fullerscreen-ui]:remove-attr(deprecate-fullerscreen-ui)
! hide "1080p Premium HD" in video quality settings menu
www.youtube.com##.ytp-quality-menu .ytp-menuitem:has(.ytp-premium-label)
! automatically click on "I understand and wish to proceed" button on age-restricted content warnings
www.youtube.com##+js(trusted-click-element, div[id^="player-container"] + #error-screen #info:has(#reason) button[aria-label*="proceed"])
! Video Page: Title and Description
! DISABLED - "hide smartimation animations" block removed (was 3 rules).
! Root cause of the missing Like button: YouTube's segmented Like/Dislike buttons are wrapped
! in <yt-smartimation>, and the rule "yt-smartimation > :not(.smartimation__content)" hides any
! direct child that isn't tagged .smartimation__content. That class no longer matches the current
! Like/Dislike wrapper (YouTube added per-category like animations, and the DOM has moved on from
! whatever structure this rule was written against), so the button kept getting hidden even after
! whitelisting one specific wrapper ID - patching individual IDs is a losing game against a DOM
! that keeps changing. Removing this cosmetic-only block guarantees the Like/Dislike buttons (and
! anything else riding inside a yt-smartimation/yt-animated-action wrapper) can never be hidden by
! it again. The only cost is you'll see YouTube's native animation flourishes (e.g. the like-button
! pop animation) instead of them being suppressed.
!
! If you want to re-hide just the animation later: right-click near the button > Inspect, find the
! element actually causing the unwanted flourish, and target that specific element/class instead of
! blanket-hiding "everything that isn't smartimation__content".
! disable live reaction overlays
www.youtube.com##yt-reaction-control-panel-view-model, yt-reaction-control-panel-overlay-view-model
! hide "Purchase" button below video
www.youtube.com##ytd-video-owner-renderer > #purchase-button
! hide "Join" button below video
www.youtube.com##ytd-video-owner-renderer > #sponsor-button
! fix existing "Subscribed" button (restore deleted button text)
www.youtube.com#$#ytd-subscribe-button-renderer[subscribe-button-invisible][style^="width"],ytd-subscribe-button-renderer[subscribe-button-invisible] yt-subscribe-button-view-model[style^="width"] { width: auto!important; }
www.youtube.com#$#ytd-subscribe-button-renderer[subscribe-button-invisible] button.yt-spec-button-shape-next--icon-leading-trailing-no-text .yt-spec-button-shape-next__secondary-icon::before {display: block; content: "Subscribed"; margin-right: 6px;}
www.youtube.com#$#ytd-subscribe-button-renderer[subscribe-button-invisible] button.yt-spec-button-shape-next--icon-leading-trailing-no-text .yt-spec-button-shape-next__secondary-icon {display: flex; align-items: center; width: inherit;}
! hide "Download" button below video
www.youtube.com###below ytd-download-button-renderer
www.youtube.com##ytd-menu-popup-renderer ytd-menu-service-item-download-renderer
! hide fundraiser badge below video title
www.youtube.com###below ytd-badge-supported-renderer
! hide that light blue "Clarify box" below video player, above video title
www.youtube.com###below > #clarify-box
! hide that "... is a public broadcast service" box between video and description
www.youtube.com###below #middle-row:has(ytd-info-panel-content-renderer)
! hide merch shelf in description
www.youtube.com###below ytd-structured-description-content-renderer #merch-shelf
! hide "Chapters" in description
www.youtube.com###below ytd-structured-description-content-renderer #items ytd-horizontal-card-list-renderer[modern-chapters]
! hide "Shorts remixing this video" in description
www.youtube.com###below ytd-structured-description-content-renderer #items ytd-reel-shelf-renderer
! hide "Music" in description
www.youtube.com###below ytd-structured-description-content-renderer #items ytd-horizontal-card-list-renderer[has-video-attribute-view-models]
! hide "Transcription" in description
www.youtube.com###below ytd-structured-description-content-renderer #items ytd-video-description-transcript-section-renderer
! hide that creator infobox with links at the end of the description box
www.youtube.com###below ytd-structured-description-content-renderer #items ytd-video-description-infocards-section-renderer
! hide "Live Chat Replay" box which sometimes appears next to the description
www.youtube.com###below #teaser-carousel
! hide merch shelf below description
www.youtube.com###below ytd-merch-shelf-renderer
! hide shitty AI summary nobody ever asked for below description
www.youtube.com###below [has-video-summary]
! hide all "Age-restricted video" notices below description, above comment section
www.youtube.com##ytd-metadata-row-container-renderer > #always-shown > ytd-metadata-row-renderer:has(a[href*="community_guidelines"],a[href*="age_restrictions"])
! hide all "Rating" notices below video description, above comment section
www.youtube.com##ytd-metadata-row-container-renderer > #always-shown > ytd-metadata-row-renderer:has(a[href*="answer/146397"])
! hide that fucking "Experiencing interruptions?" toast message because of AdBlock
www.youtube.com##tp-yt-paper-toast#toast:has(yt-button-renderer#action-button a[href*=blocker])
! Video Page: Sidebar / Related videos
! hide donation box for fundraiser videos
www.youtube.com###secondary #donation-shelf
! hide Shorts in video sidebar
www.youtube.com###columns #secondary ytd-compact-video-renderer:has(a[href^="/shorts/"])
! hide that weird channel card which sometimes appears somewhere in video sidebar
www.youtube.com###columns #secondary ytd-channel-renderer
! hide garbage videos (less than 80% like ratio) in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(.ytrb-percentage:has-text(/^(?:[0-9]|[1-7][0-9])(\.[0-9]{1,2})?%$/))
! hide "Members first" videos in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(.badge-shape-wiz--commerce)
! hide old videos (1 year and older) in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(yt-content-metadata-view-model span:has-text(/^\d+ years? ago$/))
! hide super short videos (shorter than 1 minute) in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(yt-thumbnail-overlay-badge-view-model:has-text(/^0:/))
! hide super long videos (1 hour and longer) in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(yt-thumbnail-overlay-badge-view-model:has-text(/^\d+:\d\d:/))
! hide live streams in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(.badge-shape-wiz--thumbnail-live)
! hide playlists in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(yt-content-metadata-view-model:has-text(/^Playlist/))
! hide videos with less than 2000 views in video sidebar
www.youtube.com##ytd-watch-flexy yt-lockup-view-model:has(yt-content-metadata-view-model span:has-text(/^(\d{1,3} |No |1(\.\d)?K )views?$/))
! remove video recommendations at the end of videos
youtube.com##.html5-video-player.ended-mode .ytp-fullscreen-grid
! hide videos when scrolling
www.youtube.com##.ytp-fullscreen-grid
! Live chat
youtube.com##ytd-watch-flexy[live-chat-present-and-expanded] #columns:style(padding-right: 0 !important;)
youtube.com###chat-container, ytd-watch-flexy[live-chat-present-and-expanded] #panels-full-bleed-container
! ============================
! YouTube Search Results
! ============================
! hide garbage videos (less than 80% like ratio) in Search Results
www.youtube.com##ytd-search ytd-video-renderer:has(.ytrb-percentage:has-text(/^(?:[0-9]|[1-7][0-9])(\.[0-9]{1,2})?%$/))
! hide shorts (disguised as regular videos) in Search Results
www.youtube.com##ytd-search ytd-video-renderer:has(badge-shape[aria-label="Shorts"])
! hide shorts shelf in Search Results
www.youtube.com##ytd-search ytd-reel-shelf-renderer
www.youtube.com##ytd-search grid-shelf-view-model:has(.shortsLockupViewModelHost)
! hide fluff ("People also watched", "For you", "Previously watched" etc.) in Search Results
www.youtube.com##ytd-search ytd-shelf-renderer[thumbnail-style]
www.youtube.com##ytd-search #contents > ytd-horizontal-card-list-renderer
! hide movies you can rent or "buy" in Search Results
www.youtube.com##ytd-search ytd-movie-renderer
! hide right sidebar with ads for streaming services in Search Results
www.youtube.com##ytd-search ytd-secondary-search-container-renderer:has(ytd-universal-watch-card-renderer)
! automatically toggle Cinema Mode
www.youtube.com##+js(trusted-click-element, ytd-watch-flexy:not([theater]) button.ytp-size-button)
#----------------------------------------#
! NOTE - please read: the line below hides the ENTIRE Home page video grid (no condition,
! unlike every other Home Page rule above which target specific kinds of videos). If this
! is intentional (e.g. you want a blank Home page), keep it - but it makes all the
! Home-Page-specific curation rules above (old videos, low views, watched, etc.) dead code,
! since there's nothing left on the Home page for them to act on. Kept as-is pending your
! confirmation; delete the line below if you actually want the curated Home page instead.
www.youtube.com##ytd-browse[page-subtype="home"] ytd-rich-grid-renderer
#----------------------------------------#
!FACEBOOK
! >> uBlock filters - Annoyances should remove Suggested posts without a need for additional filters <<
! Suggested for you
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])) div:not(:only-child)>div:only-child>div:only-child>div:first-child[class=""]>div:not([data-0]):has-text(/^Suggested/):upward([aria-posinset],[aria-describedby]:not([aria-posinset])):style(height: 0 !important; overflow: hidden !important;)
! Unlabelled Suggested posts (with a Follow/Join buttons)
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])) :is(h3,h4) [role=button]:has-text(/Follow|Join/):upward([aria-posinset],[aria-describedby]:not([aria-posinset])):style(height: 0 !important; overflow: hidden !important;)
! Use only if you actually have these: Suggested posts with the label next to the post date
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])):has-text(Suggested for you):style(height: 0 !important; overflow: hidden !important;)
! People You May Know
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])):has([href="/friends/"]):style(height: 0 !important; overflow: hidden !important;)
! Suggested groups
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])):has([href="/groups/discover/"]):style(height: 0 !important; overflow: hidden !important;)
! Reels and short videos (English UI)
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])):has([aria-label="Reels"]):style(height: 0 !important; overflow: hidden !important;)
! Suggested pages
www.facebook.com##:is([aria-posinset],[aria-describedby]:not([aria-posinset])):has([aria-label="Suggested pages"]):style(height: 0 !important; overflow: hidden !important;)
! Suggested for you (mobile)
m.facebook.com##[data-mcomponent="MScreen"]>div[class="m"]>div:has-text(Suggested for you)
! Removes FB's "Related discussions" panel:
facebook.com##div[role=article] span:not(>*):has-text(/^Related discussions$/):upward(span)
! FB - news and group feeds - related discussions - hide the "# related" link/button
facebook.com##div[role=button] > span:not(>*):has-text(/related/i):upward(4)
