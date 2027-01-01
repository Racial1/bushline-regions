# Trail regions for the Bushline website
GitHub allows a site 1 GB, and Bushline's trail regions are larger than that. This repository publishes the ones that don't fit on [the website](https://racial1.github.io/Bushline/), which reads them from here.

Nothing here is edited by hand. `.github/workflows/publish.yml` looks once a day for rebuilt regions in [Bushline](https://github.com/Racial1/Bushline), and publishes them with the script `web/build.py` from there. `published.txt` says when it last did. Changes to these files belong in `web/second/` there.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL) and others, see [DATA.md](https://github.com/Racial1/Bushline/blob/main/DATA.md).
