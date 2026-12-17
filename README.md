# Networked Image Stitching on Web

A web app for stitching multiple photos into one panorama, with user
accounts and a personal gallery. Final project for 523480 Computer
Engineering Project (2023).

## Features
- Upload a set of PNG/JPEG images and stitch them into a single image
- Optional "Clean and Crop" for the result
- Download the result or save it to a personal gallery
- Sign up, log in, forgot/reset password
- Gallery page to view, download and delete saved images

## How it works
Feature detection -> feature matching -> homography estimation ->
image warping (OpenCV).

## Tech stack
Python, OpenCV, Streamlit, SQLite
[+ auth library: check requirements.txt]

## For an example
Please refer to the file `Presentation_and_user_guide.pdf`

## Status
Built in 2023 and runs on localhost. Dependency versions were not
pinned, so it may not run with current library versions without
updates.

## Demo login
`_secret_auth_.json` contains test-only accounts, not real credentials.

## Credits
Libraries are listed in requirements.txt. Some references used during
development were not recorded and can no longer be listed.
