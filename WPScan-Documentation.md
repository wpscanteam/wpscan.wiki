# WPScan User Documentation

## Introduction
What WPScan is, where to find info...

### Main files

* wpscan.rb - Main file to run WPScan.
* wpstools.rb - ...
* generate_rdoc.sh - Generate the rdocs.
* conf/browser.conf.json - Configuration file for WPScan.

## Information Gathering

### Common Files
* readme.html
* debug.log
* error_log
* robots.txt
* changelog.txt

### Vulnerabilities
* Full Path Disclosure (FPD) - https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/modules/wp_full_path_disclosure.rb
* Directory Listing

### WordPress Version
* From Generator HTML meta tag
* From RSS Feeds
* From readme.html file
* From advanced detection

### XML-RPC Detection

### WordPress Folder Detection
* plugins
* wp-content

### Login Protection Detection
https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/modules/wp_login_protection.rb

### Configuration File Backup
https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/modules/wp_config_backup.rb

### Malware Detection
https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/modules/malwares.rb

### Registration Enabled

### Multisite Enabled

## Enumeration

### Passive
From HTML source code (https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/wp_detector.rb)

### Active
From directory brute forcing

### Types

* Plugins - How?
* Themes - How?
* Users - How?
* Timthumbs - what is timthumbs....

## Other features

### Login Bruteforce

How to use it?

https://github.com/wpscanteam/wpscan/blob/master/lib/wpscan/modules/brute_force.rb