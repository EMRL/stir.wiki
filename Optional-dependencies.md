## gitchart
Generates SVG charts from Git commit history for use in statistics pages. PNG output for email digests requires the optional `cairosvg` dependency.

Requires Python 3.10+ and is most easily installed using `uv`.

- https://github.com/flashcode/gitchart
- https://docs.astral.sh/uv/
- https://cairosvg.org/

**Installation (Ubuntu)**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool update-shell
source ~/.bashrc

uv tool install gitchart
uv tool inject gitchart cairosvg
```
Confirm the executable is available:

```
which gitchart
gitchart --help
```

## gnuplot
Creates PNG and SVG analytics charts that are included in statistic and digest emails.
- http://www.gnuplot.info/

**Installation (Ubuntu 20.04)**
```
sudo apt-get update -y; sudo apt-get install gnuplot -y
```

## ssmtp
Allows sending email notifications through any SMTP server, as opposed to through a local install of Sendmail of Postfix.
- https://www.havetheknowhow.com/Configure-the-server/Install-ssmtp.html

**Installation (Ubuntu 20.04)**
```
sudo apt-get update -y; sudo apt-get install ssmtp -y
```

## wkhtmltopdf
Enables the creation of monthly activity report in PDF format. These reports can then be attached to invoices if desired.
- https://wkhtmltopdf.org/

**Installation (Ubuntu 20.04)**
```
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.focal_amd64.deb;
sudo apt install ./wkhtmltox_0.12.6-1.focal_amd64.deb
```

## wp-cli
Allows for complete management of Wordpress projects
- https://wp-cli.org/

**Installation (Ubuntu 20.04)**
```
wget https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar;
chmod u+x wp-cli.phar;
sudo mv wp-cli.phar /usr/local/bin/wp
```

## xmlstarlet
Parses and formats RSS feeds for inclusion in weekly digest emails.
- http://xmlstar.sourceforge.net/

**Installation (Ubuntu 20.04)**
```
sudo apt-get update -y; sudo apt-get install xmlstarlet -y
```