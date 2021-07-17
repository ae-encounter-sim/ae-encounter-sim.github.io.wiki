## What you'll need

* Link to official rates page
    * open the game, Menu > Dreams, then put your phone in airplane mode; click on 'More details here' and you should get an error popup with the link for that particular banner
* Images from game files
    * Base path on a rooted emulator: `Root/data/data/games.wfs.anothereden`
    * Banner art path: `/files/contents/2/files/i18n/en/files/ui/lottery/bg`
    * Banner selector images path: `/files/contents/2/files/i18n/en/ui/lottery/lottery_top_cell`
        * Note: Devs seem to occasionally move these to a different parent folder; if you don't find images at the above path(s), try `files/contents/3/...`, `files/contents/4/...`, etc.

## Workflow

* Add new encounters to list
    * Update [encounter-banners.json](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/blob/master/encounter_banners.json) with new banner details
* Scrape banner rates from official rates page
    * Update [python/getbanner.py](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/blob/master/python/getbanner.py) with new banner details and run script to create new file in the [banners](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/tree/master/banners) folder
        * Variable values to update in `main` (i.e. `url`, `banner_name`, `rate_up`) can all be found on the official rates page and should match what was added to [encounter-banners.json](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/blob/master/encounter_banners.json)
* Edit images for display and add to [images/banners/](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/tree/master/images/banners) folder
    * I recommend [ImageMagick](https://imagemagick.org/index.php) for easy processing
    * Crop banner art:
        * `magick mogrify -crop 1060x720+60+0 *.png`
    * Create sprite for banner selector image:
        * Add `.normal` and `.highlighted` version to a folder, rename `.normal` to `.1normal` to order correctly
        * `magick convert *.png -append 91000.combo.png`
* Update CSS for new banner(s)
    * Add new `a.banner-select.NEWBANNER` using the same format as the others; `NEWBANNER` should be whatever `banner_short_name` was used in [encounter-banners.json](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/blob/master/encounter_banners.json)
* Update [index.html](https://github.com/ae-encounter-sim/ae-encounter-sim.github.io/blob/master/index.html) to trigger client updates for cached files
    * Update version on CSS, `encounter-banners.json`, and `character-images.json` 
        * Easiest way to do this is find css file version in head then find and replace all with new version
        * New version can be any alphanumeric combination desired, typically 10 characters but length does not matter