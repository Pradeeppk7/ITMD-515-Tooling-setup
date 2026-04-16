# ITMD Tooling Setup

This repository contains the tooling setup deliverables for the course environment:
- Git (CLI)
- SSH (GitHub authentication)
- Eclipse Temurin JDK 21 (LTS)
- IntelliJ IDEA Ultimate (Bundled Maven 3.x)
- Payara Server 6.x Community
- MySQL Community Server (and MySQL Workbench)

## Objective

Set up and verify all required development tools, authenticate GitHub access with an Ed25519 SSH key, and maintain course evidence in this repository as the single source of truth.

## Deliverables Included

### 1. Tool Version Verification
- File: `docs/tooling/versions.md`
- Includes captured outputs for:
  - `git --version`
  - `ssh -V`
  - `java -version`
  - `javac --version`
  - `asadmin version`
  - `mysql --version`

### 2. Screenshots
- Folder: `docs/tooling/screenshots/`
- Included screenshots:
  - `git_version.png`
  - `ssh_version.png`
  - `java_version.png`
  - `javac_version.png`
  - `asadmin_version.png`
  - `mysql_version.png`
  - `maven_version.png` (shows IntelliJ Bundled Maven 3)
  - `ohmygit_intro_files_branches.jpg` (Oh My Git progress)

### 3. Git Workflow Practice
Core commands practiced during setup:
- `git status`
- `git add .`
- `git commit -m "Tooling setup complete"`
- `git push`
- `git pull`

