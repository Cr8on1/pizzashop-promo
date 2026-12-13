# The Pizza Shop Surf Report: promotion

Holds only `promo.json`, the one promotion shown in the The Pizza Shop Surf Report app. The owner app writes it through the GitHub API
with a fine-grained key limited to this repo (Contents: read and write), so that key can't touch the app's code in `pizzashop-surf-report`.
GitHub Pages serves it to the app (Settings > Pages > Deploy from branch > main / root).
