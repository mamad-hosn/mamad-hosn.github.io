# Personal website

The website uses GitHub Pages and the Minimal Jekyll theme.

## Apply this update

Extract `github_personal_site_update.zip`. In your website repository, choose
**Add file > Upload files** from the repository root. Drag in the extracted
files and the `_layouts` and `assets` folders, preserving their paths, and
commit the update to `main`. Keep the existing PDFs in `assets`.

Then edit `_config.yml` to enter your contact details and upload your photo
using the instructions below. The package does not include your portrait.

| Change | File to edit |
| --- | --- |
| Email address | `email` in `_config.yml` |
| Phone number | `phone` in `_config.yml` |
| Portrait | Upload or replace `assets/photo.png` |
| Introduction | `index.md` |
| Projects | `projects.md` |
| Notes | `notes.md` |
| CV | Upload or replace `assets/CV.pdf` |

## Contact details

Edit these lines in `_config.yml`, keeping the quotation marks:

```yaml
email: "your-email@example.com"
phone: "+49 YOUR NUMBER"
photo: "/assets/photo.png"
```

The example phone number above must be replaced with your actual number.
Use the country code, such as `+49`. Spaces are allowed.
An empty phone value (`phone: ""`) hides the phone line.

## Upload your photo

Open the `assets` folder on GitHub, choose **Add file > Upload files**, and
upload your PNG named exactly `photo.png`. Commit the upload to `main`.
The filename is case-sensitive. The photo appears on the home page after
the site rebuilds. Until it is uploaded, the site leaves the photo hidden.
To use a different filename, update `photo` in `_config.yml` to match.

## Home button

The shared `_layouts/profile.html` layout provides the Home button on all
pages. It links directly to the website root, including from nested notes.
Use `layout: profile` in a page's front matter to keep this navigation.

## Update and publish

Edit a file on GitHub with the pencil button, then commit your changes to
`main`. With Pages configured for `main` and `/(root)`, GitHub automatically
rebuilds the site. Check the Actions tab if a build fails.

The CV link uses `assets/CV.pdf` with an uppercase `CV`. Replace that file
for future website CV updates.

## Validation

The configuration, page front matter, Liquid block structure, Home link,
contact links and stylesheet structure were checked locally. A full Jekyll
build and live browser check remain pending application of this update;
check that the GitHub Pages workflow succeeds after uploading it.
