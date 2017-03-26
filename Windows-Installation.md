# Plex-Board Windows Installation Instructions:
By:  seanvree@hotmail.com


## Prerequisites:
* git for windows
* choco (Cygwin)
* bundler (Cygwin)
* Ruby for windows 
* Puma
* _gem install puma -v 2.13.4 -- --with-opt-dir=C:/RailsInstaller/openssl_ - may not be necessary now.
* _gem install puma -- --with-opt-dir=C:/RailsInstaller/openssl_ 
    (If error occurs when installing puma, do this:) Fix SSL Problem
    https://github.com/hicknhack-software/rails-disco/wiki/Installing-puma-on-windows
    \- may not be necessary now.
## Install
1. Clone poject to wherever you want it to run from: `git clone https://github.com/scytherswings/Plex-Board.git`
2. Change to working DIR:  `cd Plex-Board`
3. run serversetup:  `sh serversetup.sh`

## Configuration
1. Check that `server_config.yml` has the correct settings:
    * `asset_host` should be set to the address that you plan to use to reach the server. e.g. _http://plexdashboard.example.com:3000/_

### (Optional) Register Plex-Board as a Windows service
1. Download and install NSSM: https://nssm.cc/download
2. Follow the configuration instructions: https://nssm.cc/usage

### Possible Hiccups
1. Installing `tzinfo-data` fails when running `serversetup.sh`
```
    "Compiling assets
    rake aborted!
    TZInfo::DataSourceNotFound: No source of timezone data could be found.
    Please refer to http://tzinfo.github.io/datasourcenotfound for help resolving this error.
    C:/Plex-Board/config/environment.rb:5:in `<top (required)>'
    TZInfo::ZoneinfoDirectoryNotFound: 
    None of the paths included in TZInfo::ZoneinfoDataSource.search_path are valid zoneinfo directories.
    C:/Plex-Board/config/environment.rb:5:in `<top (required)>'
    Tasks: TOP => environment
    (See full trace by running task with --trace)"
```
  Resolution: 
  1. cd to the root of the Plex-Board installation
  2. Delete `Gemfile.lock`
  3. Add this to the `Gemfile`
```
  gem 'tzinfo-data'
```
  4. Re-run `sh serversetup.sh`


