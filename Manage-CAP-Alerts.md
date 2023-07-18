## CAP Editor  <img style="float: right;" height="30" src="images/cap/caplogo.jpeg" markdown="1"> 

The **Common Alerting Protocol (CAP)** provides an open, non-proprietary
digital message format for all types of alerts and notifications. It
does not address any particular application or telecommunications
method. The CAP format is compatible with emerging techniques, such as
Web services, as well as existing formats including the Specific Area
Message Encoding (SAME) used for the United States' National Oceanic and
Atmospheric Administration (NOAA) Weather Radio and the Emergency Alert
System (EAS)

The CAP xml response follows the structure of the schema provided at
http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html

## CAP Editor Features

The CAP editor tool is a solution that provides a range of functionalities to support the NMHS in seamlessly issuing CAP. It has been developed with an aim of increasing the adoption of CAP by NMHS in Africa. Some of the key features of the tool include: 

- Possibility to run as standalone editor or integrate into Wagtail-CMS-based website
- Search Engine Optimization support to increase visibility and attract targeted traffic to an alert 
- Support for Approval Workflow from composer to approver, including commenting and email notification support 
- Interoperable XML API of Alert List and Detail for integration with CAP Aggregators - Live CAP creation and editing preview 
- Draw / Upload Polygon Functionality for Alert Area/Areas 
- Simple user friendly and mobile friendly CAP alert creation and management 
- Alert to Alert/Alerts Reference Linkage 
- Published python package with version management and changelogs https://github.com/wmo-raf/cap-editor
- Related Setup/Installation and Usage instructions 

## Creating a CAP Alert 


To create a CAP Alert access the editor from the explorer menu as below and add a new cap alert page:

![CAP Explorer](images/cap/cap_explorer.png "CAP Explorer")


------------------------------------------------------------------------

## Sections in the Alert Page and corresponding XML

The overall Document Object Model of an alert is as below:

![Alert DOM](images/cap/dom.jpg "CAP Document Object Model")

### A. Alert Identification

This is the root section of CAP corresponds to:

``` xml
<alert>
    <!-- ... -->
</alert>
```

It contains the **Message ID (identifier), Sender ID(sender), Sent
Dat/Time (sent), Message Status (status), Message Type (msgType), Scope
(scope), Restriction (restriction), Addresses (addresses), Note (note),
Reference IDs (references) and Incident ids (incidents)**.

***NOTE:*** Some fields are visible based on selection of different
parameters.

![Alert
Identification](images/cap/alert_identification.png "Alert Identification section")

### B. Alert Information

This is an optional child section of the Alert Identification Section
i.e

``` xml
<alert>
    <!-- ... -->
    <info></info>
    <info></info>
</alert>
```

Multiple instances of this section are allowed. It contains the
**Langauge (langauge), Event Category/Categories (category), Event Type
(event), Response Type/Types (responseType), Urgency (urgency), Severity
(severity), Certainty (certainty), Audience (audience), Event Code/Codes
(eventCode), Effective Date/Time (effective), Onset Date/Time (onset),
Expiration Date/Time (expires), Sender Name (senderName), Headline
(headline), Event description (description), Instructions (instruction),
Information URL (web), Contact Info (contact) and Parameter/Parameters
(parameter)**.

![Alert
Info](images/cap/alert_info.png "Alert Info")

### C. Alert Area

This is an optional child section of the Alert Info Section i.e

``` xml
<alert>
    <!-- ... -->
    <info>
        <area></area>
        <area></area>
    </info>
    <info>
        <area></area>
    </info>
</alert>
```

Multiple instances of this section are allowed. It contains the **Area
Description (areaDesc), Area Polygon/Polygons (polygon), Area
Circle/Circles (circle), Area Geocode/Geocodes (geocode), Altitude
(altitude), Ceiling (ceiling)**.

![Alert Area](images/cap/alert_area_options.png "Alert Area section")


The Alert area input accepts 4 options:
- Admin Boundary (area is picked from predefined boundaries). To use this option, ensure that admin boundaries are initially loaded. Refer to SECTION ON Uploading boundaries for instructions
![Alert Area boundary](images/cap/alert_area_boundary.png "Alert Area section")

- Polygon (drawing a polygon)
![Alert Area polygon](images/cap/alert_area_polygon.png "Alert Area section")

- Circle (drawing a circle which specifies the latitude, longitude and radius)
![Alert Area circle](images/cap/alert_area_circle.png "Alert Area section")

- Geocode (specifying area geocode name and value). Using this option presumes knowleged of the coding system
![Alert Area geocode](images/cap/alert_area_geocode.png "Alert Area section")

### D. Alert Resource

This is an optional child section of the Alert Info Section i.e

``` xml
<alert>
    <!-- ... -->
    <info>
        <resource><resource>
        <resource><resource>
        <area></area>
        <area></area>
    </info>
    <info>
        <resource><resource>
        <area></area>
    </info>
</alert>
```

The Alert area input accepts 4 options:
- File resource (takes in a file and description)
![Alert Resource](images/cap/alert_resource_file.png "Alert Resource section")

- External resource
![Alert Resource](images/cap/alert_resource_external.png "Alert Resource section")


Multiple instances of this section are allowed. It contains the
**Description (resourceDesc), MIME Type (mimeType), File Size (size),
URI (uri), Dereferenced URI (derefUri) and Digest (digest)**