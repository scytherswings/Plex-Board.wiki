#### These instructions were tested on Windows 10 as of 4/6/2017

#### Please read through the instructions before you start! I don't want you to miss any steps.

If you have any problems please let me know!

1. Install Cygwin for your platform (x86_64 most likely) http://www.cygwin.com/  
(http://www.cygwin.com/setup-x86_64.exe)

    Previous installations of `cygwin` might affect this step. If you have issues you might consider rebooting.

2. Select the `dos2unix` package when installing Cygwin. 

    Make sure to select `Full` when searching for the package! Then when you've found it, be sure to click on the `util`

    __Don't accidentally hit `Enter` when searching for this package! If you do, it will start the install without selecting this package!__

3. Install nodejs (You'll want the x64.msi) https://nodejs.org/en/download/ 
(https://nodejs.org/dist/v6.10.2/node-v6.10.2-x64.msi)

4. Download and install RailsInstaller https://s3.amazonaws.com/railsinstaller/Windows/railsinstaller-3.3.0.exe

5. Configure git once it finishes.

6. `git clone https://github.com/scytherswings/Plex-Board.git` Using the "Command Prompt with Ruby on Rails" that you just used to configure git.

7. Close and re-open "Command Prompt with Ruby on Rails" with administrator priviliges. (Right-click on the application and hit "Run as administrator")

7. `cd C:\Sites\Plex-Board`

8. `gem install bundler`

9. `C:\cygwin64\bin\dos2unix.exe serverSetup.sh`

10. `bash serverSetup.sh`

11. Edit `server_config.yml` to use a valid IP on the machine. You can see the available IP addresses from `ipconfig`.
 This file was located under `C:\Sites\Plex-Board\server_config.yml`

12. To run the server: `bundle exec rails server puma -e production` --won't work currently because windows can't fork the process. need to edit `config/puma.rb` and change `daemonize true` to `daemonize false` 

I will fix that soon. sorry.

Viola!
