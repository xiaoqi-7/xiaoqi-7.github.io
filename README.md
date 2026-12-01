# yiqiwang profile site

Personal research homepage for Yiqi Wang, built on [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and deployed to GitHub Pages at https://xiaoqi-7.github.io.

## Where things live

| To change…                      | Edit                                           |
| ------------------------------- | ---------------------------------------------- |
| Bio, affiliations, photo        | `_pages/about.md`, `assets/img/prof_pic.jpg`   |
| Papers (publications + homepage) | `_bibliography/papers.bib` (`selected = {true}` puts a paper on the homepage) |
| News                            | `_news/*.md` (one file per item)               |
| Research project pages          | `_projects/*.md`                               |
| Engineering / industry work     | `_pages/engineering.md`                        |
| CV PDF                          | `assets/pdf/Yiqi_Wang_CV.pdf`                  |
| Social links                    | `_data/socials.yml`                            |
| GitHub repos shown              | `_data/repositories.yml`                       |
| Name, URL, site-wide flags      | `_config.yml`                                  |

## Local preview

```bash
export PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Deploy

1. Create a GitHub repo named `xiaoqi-7.github.io` and push this folder to `main`.
2. The `Deploy site` workflow builds the site into the `gh-pages` branch.
3. In repo **Settings → Pages**, set the source to the `gh-pages` branch.
