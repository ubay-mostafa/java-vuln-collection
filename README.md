# java-vuln-collection

## Java Vulnerability Collection

A collection of reproducible Java (Maven) vulnerabilities sourced from the GitHub Advisory Database, organized into Dockerized test environments.


What each folder contains:
- Dockerfile: Builds and runs the vulnerable Maven application in an isolated container
- metadata.json: CVE ID, GHSA ID, affected/patched versions, CWE, CVSS score, and references
- poc.sh: Script to run the exploit or trigger the vulnerability
- README.md: Short explanation of the bug, build/run commands, and original source link

Prerequisites:
- Docker Desktop (on Windows, enable WSL integration in Docker Desktop Settings > Resources > WSL integration if running .sh scripts via bash)
- curl (for HTTP-based PoCs)

Quick Start:
1. Navigate into any vulnerability folder inside set1-with-poc/
2. Build the Docker image (see that folder's README.md for the exact tag)
3. Run bash poc.sh (or the PowerShell command listed in that folder's README.md)
