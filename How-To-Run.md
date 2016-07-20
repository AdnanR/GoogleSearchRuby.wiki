Welcome to the GoogleSearchRuby wiki!

> Note: The screenshots mentioned in the code can be found in the Docs folder.

> The Scenario Outline runs for 4 different search terms and would fail in the last iteration

Go to the Ruby Installer page at http://rubyinstaller.org/downloads/

Click on the link to download "Ruby 2.0.0 (x64)" 
> ** Don't install Ruby versions after 2.0 at present due to a problem with Cucumber libraries at present **

Install it in the default location on your PC (C:\Ruby200-x64)

select "Add Ruby executables to your path" and "Associate .rb and .rbw files with this Ruby Installation"
Run "ruby -v" to confirm Ruby is installed correctly

Next step is to install the Ruby DevKit Scroll down on the Ruby Installer page and download the Development Kit version for Ruby 2.0 (64 bit version)

Install instructions are at https://github.com/oneclick/rubyinstaller/wiki/Development-Kit

double click on the DevKit file you just downloaded (which will be named something like DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe)
it will prompt you for somewhere to unpack itself; pick something like "C:\RubyDevKit"
once the file has unpacked, bring up a command shell
cd \RubyDevKit
ruby dk.rb init
ruby dk.rb install
That should install the Ruby DevKit

Next you'll want to install the Cucumber Ruby gems, using same command shell, do following steps

gem install bundler

Go to the gem file folder (i.e. C:\git\GoogleSearchRuby)

bundle install

Install support for colored output on Windows (Optional but recommended)

follow instructions on http://qastuffs.blogspot.com.au/2011/02/how-to-install-ansicon-for-cucumber-to.html

That's all! Run cucumber on command shell and it should work fine 
> "cucumber -p htmlrpt"