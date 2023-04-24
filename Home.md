<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>Example</b> Documentation<br><span class='generated'>generated from github wiki: ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->
<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->


# NMHS Content Management System User Guide

![CMS Kit](images/home/cms_kit.jpg "CMS Kit")

## Introduction

The template Content Management System is available for any NMHS wishing to upgrade its website. This initiative was developed as part of targeted support for African NMHSs in their digital transformation journey. The template was presented to technical experts from NMHSs during a [training in early warning communications](https://public.wmo.int/en/resources/meteoworld/building-capacity-africa-achieve-early-warnings-all).

![Stepwise Approach](images/home/stepwise_approach.jpg "Stepwise Approach")


This new template offers:
- a modern design
- seamless marketing integrations
- a user-friendly CAP editor
- advanced climate data visualization tools for any NMHS seeking to upgrade its website. 

It adopts best practices in data visualization and hydro meteorological department and climate communications. All components of the website are built on free and open-source standards allowing for collaboration and contribution.

The CAP editor is expected to increase the adoption of the Common Alerting Protocol in Africa, key to increasing the reach of alerts, and their connectivity to broadcast, web and mobile networks. Africa remains one of the world's most vulnerable regions to climate change and increasing extremes. Increasing the protection of the population through improved climate and early warning communications is crucial. 

## Considerations during the design & development phase

During the design and development phase, fundamental factors were taken into consideration to ensure the delivery of a Content Management System that would improve the efficiency of management. 

![CMS Features](images/home/features.jpg "CMS Features")

It factored in:
- Well defined content structure and pages management, 
- User-friendly interface with a modern look and feel
- Great user experience and ease in locating content
- A decentralized CMS architecture was adopted to allow management of departmental sections by different user roles and allow for content moderation and publishing workflows. ![centralization](images/home/centralization.jpg "centralization")


## Delivery and support

For a smooth and efficient delivery of the CMS and customization of the website template to the NMHS, a step by step process will be adopted. The quality and interactivity of the website is first assessed followed by approaching and presenting the CMS and integrating feedback. Thereafter, willing/potential members for support are identified together with a focal point for coordination. The CMS is then installed and training on the configuration of CMS and customization of the website conducted. Additionally, learning materials, documentations and guides are provided alongside follow-up support in troubleshooting

![CMS Support](images/home/support.jpg "CMS Support")

## Integrations

- Integration with Mailchimp and Mautic email marketing
- Creating forms to collect user registration data
- Saving / Exporting data to spreadsheet
- Integration with Online Meeting Platforms
- Google Translation
- Embedding Multimedia Content - Youtube etc
- Contact Us & Feedback Forms that goes to the correct staff
- Layer manager for upload and geovisualization of raster and vector products
- CAP Alert Editor
- Integration with Norwegian Meteorological Institute City Forecasts API (yr.no)

## Contents

Navigate to any of the pages below for more information or use the right sidebar:- 
* [Configuring workflows for moderation](https://github.com/wmo-raf/nmhs-cms/wiki/Configuring-workflows-for-moderation)
* [Find Your Way Around](https://github.com/wmo-raf/nmhs-cms/wiki/Find-Your-Way-Around)
* [Manage CAP Alerts](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-CAP-Alerts)
* [Manage City Forecasts](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-City-Forecasts)
* [Manage Collections](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Collections)
* [Manage Documents](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Documents)
* [Manage Forms](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Forms)
* [Manage Images and Icons](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Images-and-Icons)
* [Manage Layers](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Layers)
* [Manage Menus](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Menus)
* [Manage Pages](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Pages)
* [Manage Settings](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Settings)
* [Manage Snippets](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Snippets)
* [Manage Users and Roles](https://github.com/wmo-raf/nmhs-cms/wiki/Manage-Users-and-Roles)