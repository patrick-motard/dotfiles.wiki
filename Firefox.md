# Firefox

## Extensions List
* [LastPass](https://addons.mozilla.org/en-US/firefox/addon/lastpass-password-manager/) - password manager
* [Vivium-FF](https://addons.mozilla.org/en-US/firefox/addon/vimium-ff/?src=search) - vim keybinds for navigating webpages
* [firefox color](https://color.firefox.com) - color theme creator by the firefox team at mozilla
* [uBlock Origin ](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/?src=search) - add blocker
* [Google Search Navigator](https://addons.mozilla.org/en-US/firefox/addon/the-google-search-navigator/?src=search) - keybinds for navigating google search page

### Firefox Color

I've made a few themes based on the [Nord color scheme](https://github.com/arcticicestudio/nord).

#### [Nord (red)](https://color.firefox.com/?theme=XQAAAALUAAAAAAAAAABBKYhm849SCiazH1KEGccwS-xNVAVXeGEiojU3WeY5332Ug6Nh9vtrXfuUW8Xe60pkH_aWvF1eMKgONk0AWqMWFx-PNjjrzaBUa_qJUP4wyH7oxRjjo2pPcVIQ-9Bl3KJd46-d1neZCDonGFm_YIY043xKzeyo-1lVWQFYEQFht4yvoHg3yRiGVuNOh762YjcuSWvpsMS0axd4OiX_fHYak__qxvgA)
![Firefox - Nord (red)](https://raw.githubusercontent.com/patrick-motard/dotfiles/master/.config/dotfiles/screenshots/nord-firefox-red.png)
#### [Nord (green)](https://color.firefox.com/?theme=XQAAAALWAAAAAAAAAABBKYhm849SCiazH1KEGccwS-xNVAVXeGEiojU3WeY5332Ug6Nh9vtrXfuUW8Xe60pkH_aWvF1eMKgONk0AWqMWFx-PNjjrzaBUa_qJUP4wyH7oxRjjo2pPcVIQ-9Bl3KJd46-d1neZCDonGFm_YIY043xKzeyo-1lVWQFYBGfQJpqE3SoMloSuyCzjHme0h5iZ9YFl_HqwGvROrdWYd3a1f__TLrAA)
![Firefox - Nord (green)](https://raw.githubusercontent.com/patrick-motard/dotfiles/master/.config/dotfiles/screenshots/nord-firefox-green.png)

## Troubleshooting

#### "Sorry. We’re having trouble getting your pages back. We are having trouble restoring your last browsing session. Select Restore Session to try again."

Firefox has this annoying behavior of not restoring tabs automatically if you pkill the firefox process, it crashes, or you reboot your system while the browser is still open. Setting the following in your `about:config` (type that in your address bar) will fix that. Allowing firefox to restore tabs (if you have it set to do so) automatically without prompting you, no matter how firefox is closed.

In `about:config` set `browser.sessionstore.max_resumed_crashes` to `-1`