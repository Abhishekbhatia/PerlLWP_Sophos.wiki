Output : perl ReadOnline.pl
########################################################################################################
Please wait...Expecting more data from the web http://mbd.hu/uris/
Directories received : 2017_04_16_08_31_30/ 2017_04_16_08_32_58/
Password for the zip file prepared successfully
Link to the zip file is : http://mbd.hu/uris//2017_04_16_08_32_58//urilist.zip
Save Location is : /home/abhishek.bhatia/urilist.zip
File received successfully at the location : /home/abhishek.bhatia/urilist.zip
Unzipping the file /home/abhishek.bhatia/urilist.zip by Executing : unzip -P ****  /home/abhishek.bhatia/urilist.zip
Most common occuring link is :http://www.salviakft.hu/rR4256Fhg/G33fhgEERr35.txt?msg=utm
Message from the link http://www.salviakft.hu/rR4256Fhg/G33fhgEERr35.txt?msg=utm is
 Security made simple

Execution Complete















#!/usr/bin/perl

use strict;
use warnings;
use LWP::Simple;
use HTML::Parse;
use Time::Local;
use Data::Dumper;

my $URL = 'http://mbd.hu/uris/';
my @passwords;
my $linkCount=scalar(@passwords);
my $pwd = `pwd`;
chomp($pwd);

######################### Subrotuine Calls ##############################################
print "#" x 104;
print "\nPlease wait...Expecting more data from the web $URL\n";
until ($linkCount == 2) #Waiting for a new directory to be formed so that the name of the old directory could be used as a password.
{
    &getDirectoryName;
}
sleep (3);
print "Directories received : @passwords\n";
my $password=&prepareFilePassword;
my $filePath=&getZipFile;
&unzipFile($filePath, $password);
&extractCommonURIandPrintMessage;
print "Execution Complete\n";
print "#" x 104;
print "\n";

############################ Subroutines section ##############################################
sub getDirectoryName
{
my $html = get ($URL);
my $parsed_html = HTML::Parse::parse_html($html);
    for(@{ $parsed_html->extract_links()})
    {
        my $link = $_->[0];
        if ($link =~ /\_+/)
        {
            $link =~ s/\_//g;
	            $link =~ s/\///g;
            if (!(exists $passwords[0]))
            {
                push (@passwords,$_->[0]);
            }
            else
            {
                my $temp=$passwords[0];
                $temp =~ s/\_//g;
                $temp =~ s/\///g;
                if ($temp != $link)
                {
                    push (@passwords,$_->[0]);
                }
            }
        }
    }
    $linkCount=scalar(@passwords);
}


sub prepareFilePassword
{
    my @e = split(/\_/,$passwords[0]);
    $e[-1] =~ s/\///g;
    my $gmtime = timegm($e[5],$e[4],$e[3],$e[2],$e[1]-1,$e[0]);
    print "Password for the zip file prepared successfully\n";
    return $gmtime;

}

sub getZipFile
{
    my $zipFileLocation = $URL."$passwords[1]";
    my $zipHtml = get ($zipFileLocation);
    my $parsed_zipHtml = HTML::Parse::parse_html($zipHtml);
    my @zipFile;

    for (@{ $parsed_zipHtml->extract_links()})
    {
        next if ($_->[0] !~ /\.zip$/);
        my $ziplink = $_->[0];
        push (@zipFile,$ziplink);
}

    my $link = qq($URL/$passwords[1]/$zipFile[0]);
    print "Link to the zip file is : $link\n";

    my $saveLocation = $pwd."/urilist.zip";

    print "Save Location is : $saveLocation\n";

    my $rc = getstore($link,$saveLocation);
    if (is_success($rc))
    {
        print "File received successfully at the location : $saveLocation\n";
    }
    else
    {
        die "Cant receive file due to : $!\n";
    }

    return $saveLocation;
}

sub unzipFile
{
    my ($fileName,$password) = @_;
    print "Unzipping the file $fileName by Executing : unzip -P ****  $fileName\n";
    eval
    {
        `unzip -o -P $password $fileName`;
    };
    if ($@)
    {
        print "Cant unzip the file : $fileName because : $!\n";
        exit;
    }
}


sub extractCommonURIandPrintMessage
{
    my $uriFile = $pwd."/urilist.txt";
my $outFile = $pwd."/urilistCombined.txt";

    open (URI,"<","$uriFile") or die "Can't open file : $!\n";
    open (OUTFILE,">>","$outFile") or die "Can't open outfile : $!\n";
    my %URIHash;
    my $count=0;
    while (<URI>)
    {
        print OUTFILE $_;
    }
    close(URI);
    close(OUTFILE);

    open (OUTFILE,"<","$outFile") or die "Can't open outfile : $!\n";
    while (<OUTFILE>)
    {
        chomp($_);

        if (exists $URIHash{$_})
        {
            $URIHash{$_}=$URIHash{$_}+1;
        }
        else
        {
            $URIHash{$_}=1;
        }
    }
    my $highestValue=1;
    my $tempKey;
    foreach (keys %URIHash)
    {
        if ($URIHash{$_} > $highestValue)
        {
            $highestValue = $URIHash{$_};
            $tempKey = $_;
        }
    }
    print "Most common occuring link is :$tempKey \n";

    my $message = get ($tempKey);
    print "Message from the link $tempKey is \n $message\n";	



