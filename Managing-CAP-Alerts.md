## Creating a CAP Alert

With capeditor successfully installed, both the Alert Listing page and
Alert Detail page will be available on wagtail admin interface.

    - AlertList
       |_ Alert 1
       |_ Alert 2

Create an `Alert Listing Page` by adding it as a child page and
specifying the title of the page. This page will host a list of all
alerts created.

![Alert List Page](images/alert_list.png "Alert List Page")

Create one or more `Alert Page` by adding it as a child to the
`Alert Listing Page`

![Alert Detail Page](images/alert_detail.png "Alert Detail Page")

------------------------------------------------------------------------

## Sections in the Alert Page and corresponding XML

The overall Document Object Model of an alert is as below:

![Alert DOM](images/alert_sections/dom.jpg "CAP Document Object Model")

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
Identification](images/alert_sections/alert_id.png "Alert Identification section")

### B. Alert Info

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

![Alert Area](images/alert_sections/alert_area.png "Alert Area section")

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

![Alert
Resource](images/alert_sections/alert_resource.png "Alert Resource section")

Multiple instances of this section are allowed. It contains the
**Description (resourceDesc), MIME Type (mimeType), File Size (size),
URI (uri), Dereferenced URI (derefUri) and Digest (digest)**