# 1.Read settings from settings.ini (created on the first stage)

#!/usr/bin/perl
print "Starting classify  $ARGV[0]\n";
if ( ! $ARGV[0] eq "")
{
chdir($ARGV[0]);
}