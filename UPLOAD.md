# Upload to Tebex (Season 3 theme)

After pulling these files, paste into Tebex (Flat-based custom theme).

## 1. Theme CSS

**Webstore → Design → Themes → Custom Theme**

- Replace entire CSS with contents of `theme.css`

## 2. Templates

**Webstore → Design → Templates → Custom Template (base: Flat)**

| Tebex slot | File in this repo |
|------------|-------------------|
| Layout | `layout.html` |
| Index | `index.html` |
| Category | `category.html` |
| Package | `package.html` |
| Package Footer | `package_footer.html` |
| Checkout | `checkout.html` |
| Username | `username.html` |
| Featured Package module | `module.featuredpackage.html` |
| Gift Card Balance module | `module.giftcardbalance.html` |
| (other modules as needed) | matching `module.*.html` |

## 3. After upload

1. Hard-refresh https://store.theapex.gg (Ctrl+Shift+R)
2. Confirm announcement bar reads `Season 3 · $1,200 · Aug 21` (not `Â·`)
3. Homepage hub should say Teams & Clash — no Campaign / Gauntlet / Realms
4. Set featured modules: Season Starter, Gladiator, IMMORTAL (when packages exist)
5. Apply panel changes from `STORE_CATALOG_S3.md`

## Note

Critical Clip Frame / header rules also live inline in `layout.html` because Tebex can truncate late `theme.css`. Keep both in sync if you edit card surfaces.
