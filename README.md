# On-premises PoV Playbook

A hands-on playbook for a Splunk AppDynamics proof of value on the classic on-premises platform. It installs Enterprise Console 26.7.4, Controller and Events Service 26.7.3, and EUM Services 26.7.3, then monitors Field Desk, a small Java and MySQL order desk, through to a 45-minute playback.

This is the Linux host install. The Virtual Appliance path is a separate playbook.

Open `index.html` in a browser, or from this directory:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Then browse to `http://127.0.0.1:8765/`.

Regenerate the chapter pages after editing `content/`:

```sh
python3 build.py
```

The sample application is in `sample-app/`. Chapter pages are generated. Edit the fragments in `content/`, not the HTML files at the repository root.
