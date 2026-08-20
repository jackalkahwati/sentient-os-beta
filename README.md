# Sentient OS — requests and questions

This repository is an **intake tracker only**. It contains no source code and no
builds. Sentient OS itself is in **private beta** and is not publicly distributed.

- **Website:** https://sentient-os-rouge.vercel.app
- **Terms of Use:** https://sentient-os-rouge.vercel.app/terms.html
- **Privacy Notice:** https://sentient-os-rouge.vercel.app/privacy.html
- **Notices & Licences:** https://sentient-os-rouge.vercel.app/notices.html

## What to open an issue for

| Use this | For |
|---|---|
| [Beta access request](../../issues/new?template=beta-access.yml) | Ask to be added to the private beta |
| [Source code request](../../issues/new?template=source-request.yml) | Request corresponding source for GPL/LGPL components, or the OpenStreetMap-derived database (ODbL) |
| [Privacy or licence question](../../issues/new?template=question.yml) | Anything about the Privacy Notice, attributions, or licences |

**Please do not post personal information** (email, phone, address) in a public
issue. A GitHub account is the only credential needed — replies happen here.

## Beta access, in short

Access is granted by approval, one tester at a time — **opening a request does not
grant access to anything.** Every request is read and decided by hand, and there is
no obligation to approve any of them.

If you are approved, here is exactly what happens: you get a **read-only collaborator
invite** to the private build repository, and a reply on your issue with the download
link. Accept the invite, download the image, and follow the install steps in that
repo. Access is personal to you and can be withdrawn at any time. Builds are signed with AOSP test keys,
are not for production or emergency use, and **may not be redistributed, mirrored,
or shared**. Because the beta is not publicly distributed, builds cannot be sent to
embargoed destinations or restricted parties.

## Source availability

Sentient OS is built on the Android Open Source Project. The distributed image
includes components under the GNU GPL **v2 and v3** and in some cases the LGPL —
including the Linux kernel (GPLv2) and eSpeak NG phoneme data (GPLv3). For at least
three years from the date each image is distributed, a complete machine-readable
copy of the corresponding source for those components is available to anyone who
requests it, at no charge beyond the reasonable cost of media for physical delivery.
Open a [source code request](../../issues/new?template=source-request.yml). Nothing
in the Terms of Use limits your rights under the GPL, LGPL, or any other
open-source licence covering a component.

On-device geocoding and routing use data derived from OpenStreetMap — © OpenStreetMap
contributors, under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
The derived database ships inside the image on those terms and can also be requested
separately here.

## Independence

Independent project built on publicly available AOSP code. Not endorsed, sponsored,
certified, or reviewed by Google; has not passed Android compatibility or GMS
certification; includes no Google Play services; not an "Android" product.
Android™ is a trademark of Google LLC.
