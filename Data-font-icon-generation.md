This is a reminder for Jason. In order to generate the font you must own http://www.glyphish.com/. Font is generated using https://github.com/FontCustom/fontcustom.   

1. Add new SVGs (normal & selected) to folder
2. Run 'fontcustom compile'
3. Replace similar code in assets/stylesheets/categories.css with that generated from assets/stylesheets/icons.css
4. Take the content location lines and repeat them below
5. Copy the *-selected* named ones content (e.g. "\f12f") and remove the *-selected* lines
6. Replace remaining lines content: with the copied ones from the *-selected* ones