=== Koncerdiva ===
Contributors: koncerdiva
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 1.1.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A theme for venues, artists and organizers: a clear program of what's on, with ready-made layouts and no page builder needed.

== Description ==

Koncerdiva is a theme for anyone with a program to show: concert venues, clubs, festivals, musicians, DJs, comedy nights, sports teams and venues.

It comes with ready-made layouts for the homepage, single events, performers and venues, and you choose between them in Appearance → Customize → Koncerdiva. Colors, fonts and corner style are set there too, with a live preview and automatic contrast checking so text stays readable.

Events, performers and venues are added with the free companion plugin, Koncerdiva Core. The theme suggests it after activation. Without the plugin, Koncerdiva works as a clean theme for ordinary pages and posts.

== Installation ==

1. In your admin panel, go to Appearance > Themes and click the Add New button.
2. Click Upload Theme, choose the zip file and click Install Now.
3. Click Activate.
4. Install and activate the Koncerdiva Core plugin to add events, performers and venues.
5. Go to Appearance → Customize → Koncerdiva to choose layouts, colors and fonts. In the Koncerdiva Hub you can load sample events to see the theme with content.

== Frequently Asked Questions ==

= Do I need the Koncerdiva Core plugin? =

You need it for events, performers and venues. The theme works without it, but then it only shows ordinary pages and posts.

= Does it work with the block editor? =

Yes. Pages and posts are written in the block editor, and the editor uses the same fonts and colors as your site.

== Changelog ==

= 1.1.1 =
* Layouts have their own panel in the Customizer, "Koncerdiva layouts", with a section per kind of page (Homepage, Single event, Performer pages, Event lists). Opening a section shows a page of that kind in the preview, and settings that don't apply to your choice are hidden.

= 1.1.0 =
* All theme settings (colors, fonts, corner style, layouts) are now in the Customizer (Appearance → Customize → Koncerdiva), with a live preview of the real site. "Color the logo automatically" is under Site Identity, next to the logo.
* On phones, a ticket bar stays at the bottom of the event page, so tickets are always one tap away.
* Add to calendar under the ticket button: Google Calendar, Apple Calendar and Outlook (with Koncerdiva Core 1.1.0).
* "On sale soon": before tickets go on sale, the ticket button shows the on-sale date and switches to Buy tickets by itself (with Koncerdiva Core 1.1.0).
* Countdown to the featured event on the homepage (days, hours, minutes; "Today" on the day). Can be switched off in Customize → Koncerdiva → Layouts.
* Hooks for add-ons: more layouts in the Customizer, a spot next to the logo in the header, and the items of the default menu.
* Performer pages show the performer's genres (with Koncerdiva Core 1.1.0).
* The header stays at the top while you scroll. On a performer page in the Hero layout it lies on the photo and turns white; add-ons can do the same on their photo pages.
* "Color the logo automatically" (Customize → Site Identity): a one-color logo takes the text or accent color, and turns white on a photo.
* Menus show submenus: the header menu and the footer menu show child items (one level). In the header they open as a dropdown with the mouse, the keyboard or a tap; on phones they are listed under their parent.
* The phone menu keeps keyboard focus inside it while it is open, shows a close (X) button, and closes with Escape.
* Very long titles and words wrap, and embeds and code blocks fit the screen, instead of making the page wider than the screen.
* The "Install Koncerdiva Core" notice can be dismissed.
* Text now in American English.
* Add-ons can put a small label after a layout's name in the Customizer.
* Add-ons can add a line right after an event's title (all three event layouts).
* Split event layout: a wide photo (wider than tall) is shown whole instead of cropped to the poster frame.
* The keyboard focus ring, outline buttons, quote bars and the sticky-post edge use the readable accent color, so they stay visible in every color theme.
* The color settings warn when buttons or labels are hard to see on the background (own colors).
* "Events are listed by" (Customize → Koncerdiva → Layouts): Event name (venues, festivals) or Place (bands, artists, DJs: the city leads, with the venue and support act under it).
* The homepage's "See all" button only shows when What's on has more events than the homepage lists.
* Hook for add-ons: a spot in the footer after the footer menu.
* Fixed: a page chosen as the homepage under Settings → Reading is now shown as the homepage (the Koncerdiva homepage layouts are used with "Your latest posts").

= 1.0.1 =
* Works with Koncerdiva Core 1.0.1.
* Homepage "Featured + Grid": the photo now stays inside the page margins.

= 1.0.0 =
* First release.

== Copyright ==

Koncerdiva WordPress Theme, Copyright 2026 Koncerdiva
Koncerdiva is distributed under the terms of the GNU GPL.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

== Resources ==

Fonts (all bundled in assets/fonts, each with its license file):

* Fraunces, Copyright 2020 The Fraunces Project Authors (https://github.com/undercasetype/Fraunces)
  License: SIL Open Font License, 1.1, https://openfontlicense.org
* Inter, Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)
  License: SIL Open Font License, 1.1, https://openfontlicense.org
* Oswald, Copyright 2016 The Oswald Project Authors (https://github.com/googlefonts/OswaldFont)
  License: SIL Open Font License, 1.1, https://openfontlicense.org
* Playfair Display, Copyright 2017 The Playfair Display Project Authors (https://github.com/clauseggers/Playfair-Display)
  License: SIL Open Font License, 1.1, https://openfontlicense.org
* Source Sans 3, Copyright Google Inc. / Adobe (https://github.com/adobe-fonts/source-sans)
  License: SIL Open Font License, 1.1, https://openfontlicense.org
* Space Grotesk, Copyright 2020 The Space Grotesk Project Authors (https://github.com/floriankarsten/space-grotesk)
  License: SIL Open Font License, 1.1, https://openfontlicense.org

Screenshot images (all from StockSnap.io, released under CC0, https://creativecommons.org/publicdomain/zero/1.0/):

* https://stocksnap.io/photo/liveperformance-audience-CJIKPS1FVB (Max D)
* https://stocksnap.io/photo/concert-stage-P7JJ4LKNK8 (Marc-Antoine Dépelteau)
* https://stocksnap.io/photo/people-man-6WUCZ7UF5V (Zachrie Friesen)
* https://stocksnap.io/photo/music-concert-D14AE6DFF7 (Daniel Ebersole)

Source code: the uncompiled SCSS and JavaScript are included in assets/src.
They are compiled with @wordpress/scripts (npm run build).
