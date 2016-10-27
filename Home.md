<p><a href="https://travis-ci.org/cbrightly/BackupScript" target="_blank"><img src="https://travis-ci.org/cbrightly/BackupScript.svg?branch=master"></a></p>
<p><h1>Backup Script for BASH: backup.sh</h1>

<I>BackupScript is a useful BASH script for backing up a users home directory (if the user is not 'root') or for backing up entire system (if run as 'root' / with root permissions). It also backs up /var/www into a separate archive by default.</I></p>

<h2>Usage</h2>
For now, using the script is a rather straightforward affair:

    bash backup.sh

While under heavy development, you can run some simple commands to make the script run a bit more smoothly, just copy and paste as little as one line and you should be OK!<br /><br />

    chmod a+x backup.sh


This allows you to run the script with the following command instead of the above command, which requires a call to BASH

    ./backup.sh


...and then you are good to go!<br /><br />
<h2>Human Readable 
Changelog:</h2> <ul> <li>Removed 
HTML formatting from README file<br 
/></li> <li>Added a correctly 
formatted README.md<br /></li> 
<li>Initial commit of work on 
gh-pages branch<br /></li> </ul>
<br />
    <ul> <h2>Notes:</h2> <br /> As 
of now the script does <b>not</b> 
accept any arguments, however you 
can modify the .sh file itself for 
customization of variables;<br /> I 
plan to add code allowing for 
runtime arguments to be used to set 
the backup source, destination, 
backup retention (and duration of 
retention) among other things...<br 
/> Also feel free to submit requests 
for features or bug fixes at my <a 
href="https://github.com/cbrightly/BackupScript/" 
target="_blank">github page</a> for 
this project.

<h2>TODO:</h2>
<ul>
      <li>Add ability to pass switch setting source directory</li>
      <li>Add ability to pass switch setting destination directory</li>
      <li>Add switch for file and folder backup exclusions</li>
      <li>Add optional switch to include or exclude WWW_ROOT (included by default)</li>
      <li>Optional switch to set source directory for WWW_ROOT</li>
      <li>Add optional switch to set compression variable &amp; arg: tgz, bz2, ???</li>
      <li>Optional switch to make backup destination external dev, mounted remote FS or SCP host</li>
</ul>