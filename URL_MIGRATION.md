# URL Migration: Old Expanse User Guide → This Site

This document maps every public URL of the old Expanse user guide to its
location on this site, so external links keep working during and after the
migration. It is the source of truth for the redirect configuration that will
be put in place on the old page.

## Old URL space

The old guide is a single HTML page,
`https://www.sdsc.edu/systems/expanse/user_guide.html`, with exactly 14
anchors: the section containers `#narrow-wysiwyg-1` through
`#narrow-wysiwyg-14` (used by the page's own table of contents). The section
headings in the old page carry no `id` attributes, so no deeper anchors exist:
the page URL plus these 14 anchors is the complete old URL space.

## Mapping

| Old URL | Section | New URL |
| --- | --- | --- |
| `https://www.sdsc.edu/systems/expanse/user_guide.html` | (whole guide) | `https://expanse-docs.sdsc.edu/` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-1` | Technical Summary | `https://expanse-docs.sdsc.edu/` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-2` | System Access | `https://expanse-docs.sdsc.edu/system-access` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-3` | Modules | `https://expanse-docs.sdsc.edu/modules` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-4` | Account Management | `https://expanse-docs.sdsc.edu/account-management` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-5` | Job Charging | `https://expanse-docs.sdsc.edu/job-charging` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-6` | Compiling Codes | `https://expanse-docs.sdsc.edu/compiling` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-7` | Running Jobs on Expanse | `https://expanse-docs.sdsc.edu/running-jobs` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-8` | Using GPU Nodes | `https://expanse-docs.sdsc.edu/gpu-nodes` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-9` | Data Movement | `https://expanse-docs.sdsc.edu/data-movement` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-10` | Storage | `https://expanse-docs.sdsc.edu/storage` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-11` | Expanse AI Resource | `https://expanse-docs.sdsc.edu/expanse-ai` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-12` | Composable Systems | `https://expanse-docs.sdsc.edu/composable-systems` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-13` | Software | `https://expanse-docs.sdsc.edu/software` |
| `https://www.sdsc.edu/systems/expanse/user_guide.html#narrow-wysiwyg-14` | Citations & Publications | `https://expanse-docs.sdsc.edu/citations` |

Each mapping was verified in two directions: the section heading of every old
anchor matches the title of the target page, and every target URL returns 200
on the live site.

## Notes

- The ready-to-paste redirect script built from this table is
  `old-page-redirect.html` in this repository; deploy it on the old page
  after the DNS change to expanse-docs.sdsc.edu is in place.
- The old page cannot send per-anchor HTTP redirects (the anchor never reaches
  the server). The redirect on the old page should therefore be a small script
  that reads `window.location.hash` and forwards to the mapped page, falling
  back to the site root for unknown or empty anchors. This table is the data
  source for that script.
- Content is preserved verbatim from the old guide, with one heading-level
  exception: the old "2FA with Authenticator Authenticator (Required)"
  heading (a duplicated word inherited from the source) is published as
  "2FA with Authenticator (Required)". No other headings were renamed.
