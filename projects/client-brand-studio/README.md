# Client Brand Studio

Client Brand Studio is a local software tool I developed through [CX83 Labs](https://cx83labs.com/) to turn approved artwork and brand decisions into a consistent set of usable files.

It combines an AI assisted workflow with a Python production engine and an MCP server. The AI host helps organize the work. Local commands inspect the assets, build draft deliverables, record reviews, and package the result.

## The problem

A logo alone does not give a business everything it needs. Websites, documents, social posts, and vendors need different file formats and sizes. Changes also need a clear record of which artwork and decisions were approved.

My goal was to make that process repeatable while keeping approval and quality checks explicit.

## What I built

* A local MCP interface for project creation, asset import, context review, draft builds, and packaging.
* A Python workflow that keeps source files, working files, draft output, and approval evidence organized.
* Image and vector inspections, color contrast checks, export recipes, manifests, and package validation.
* Generated brand guides, logo derivatives, and document and social templates.
* Separate technical review, artwork approval, package review, and release steps.

## Output preview

The image below is a rendered page from a CX83 Labs draft brand standards document produced by the application. It shows the recorded palette, positioning, proposed status, and logo treatment.

![Client Brand Studio generated draft brand standards](../../assets/client-brand-studio-preview.png)

This is an actual draft output from my own brand project. It is not a customer approval or a claim that the package is ready for commercial print.

## Workflow

1. Create a project and import the source artwork.
2. Record the brief, palette, typography, and intended uses.
3. Review the supplied artwork and configure export treatments.
4. Build the draft files and inspect the results.
5. Record the required human reviews and approvals.
6. Validate and package the release.

## Technology

Python, MCP, Pillow, FontTools, ReportLab, pypdf, SVG, Inkscape, and resvg.

## Current status

The installed version is 0.8.5, an assisted trial for Mac with Apple silicon. Windows support is prepared but has not been executed. It runs locally through a supported AI host rather than a public web application.

The generated files still require visual review. A successful build is not approval of artwork, licensing, or print readiness.

## About this repository

This folder is the public portfolio case study for Client Brand Studio. The implementation is maintained separately.

**Author:** Mike Hankins, RN<br>
**Contact:** [mike@cx83labs.com](https://mail.google.com/mail/?view=cm&fs=1&to=mike%40cx83labs.com)<br>
[Return to my portfolio](../../README.md)
