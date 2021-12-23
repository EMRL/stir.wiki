## gitchart
Enables commit history interactive svg charts to be included in statistic pages and emails. To be able to include PNG charts in email digests, make to also install the optional `gitchart` dependency `cairosvg`. Requires Python 3.7+

- https://github.com/flashcode/gitchart
- https://cairosvg.org/

#### Installation (Ubuntu 20.04)
```
sudo apt-get update; sudo apt-get install python3-pip -y;
sudo pip install pygal cairosvg sudo 
git clone git@github.com:flashcode/gitchart.git;
cd gitchart;
sudo $ python setup.py install
```

## gnuplot
Creates PNG and SVG analytics charts that are included in statistic and digest emails.
- http://www.gnuplot.info/

#### Installation (Ubuntu 20.04)
```
sudo apt-get update -y; sudo apt-get install gnuplot -y
```

## ssmtp
Allows sending email notifications through any SMTP server, as opposed to through a local install of Sendmail of Postfix.
- https://www.havetheknowhow.com/Configure-the-server/Install-ssmtp.html

#### Installation (Ubuntu 20.04)
```
sudo apt-get update -y; sudo apt-get install gnuplot -y
```

## wkhtmltopdf
Enables the creation of monthly activity report in PDF format. These reports can then be attached to invoices if desired.
- https://wkhtmltopdf.org/

#### Installation (Ubuntu 20.04)
```
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.focal_amd64.deb;
sudo apt install ./wkhtmltox_0.12.6-1.focal_amd64.deb
```

## wp-cli
Allows for complete management of Wordpress projects
- https://wp-cli.org/

#### Installation (Ubuntu 20.04)
```
wget https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar;
chmod u+x wp-cli.phar;
sudo mv wp-cli.phar /usr/local/bin/wp
```

## xmlstarlet
Parses and formats RSS feeds for inclusion in weekly digest emails.
- http://xmlstar.sourceforge.net/

#### Installation (Ubuntu 20.04)
```
sudo apt-get update -y; sudo apt-get install xmlstarlet -y
```