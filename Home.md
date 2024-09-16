## Welcome to the Temporal-Abstract-Spec wiki

As the Abstract Conceptual Model for Time OGC23-049 is approved and is being published, some of the content below may be unnecessary and could be removed.

1. [Minutes of the OGC Temporal Domain Working Group](https://github.com/opengeospatial/Temporal-Abstract-Spec/wiki/Minutes-of-the-Temporal-Domain-Working-Group)

1. We are also experimenting with using an [OGC Slack channel #temporal-DWG](https://ogcpublic.slack.com/archives/C064QBQV5U2)

1. [Current Workplan](https://github.com/opengeospatial/Temporal-Abstract-Spec/wiki/Temporal-DWG-Workplan)

1. Existing standards:

    [ISO19111](https://www.iso.org/standard/74039.html) has largely supplanted the now outdated [ISO19108](https://www.iso.org/standard/26013.html);

    [ISO8601](https://www.iso.org/iso-8601-date-and-time-format.html) is being updated for open ended time intervals;

    [ISO34000](https://www.iso.org/standard/77019.html) includes terminology suitable for the relativistic regime, but several different definitions of a `timescale`.

1. Restrictive profiles of existing standards:

    [IETF RFC3339 Date and Time on the Internet: Timestamps](https://datatracker.ietf.org/doc/html/rfc3339) is a useful restriction of ISO8601;

    [W3C Data and Time Format](https://www.w3.org/TR/NOTE-datetime) is another restriction of ISO8601. 

1. Useful [References](https://github.com/opengeospatial/Temporal-Abstract-Spec/wiki/Bibliography-and-Useful-References)

1. Stakeholders in temporal infrastructure:

    ISO established an [Ad Hoc group on Time](https://committee.iso.org/sites/tc211/home/resolutions.html) and published a Temporal Vocabulary ISO34000. There is also an approved ISO project to develop tags to indicate a variety of widely used calendars;

    [OGC Naming Authority](https://www.ogc.org/about-ogc/policies/ogcna/) has a [machinable register of some Temporal Coordinate Reference Systems](https://defs.opengis.net/vocprez/object?uri=http%3A%2F%2Fwww.opengis.net%2Fdef%2Ftrs%2F&_profile=skos);

    [BIPM](https://www.bipm.org/en/) is responsible for coordinating atomic time across the globe and maintaining a civil Universal Coordinated Time (UTC) which is the basis for the Gregorian Calendar. It also defines the fundamental constants, such as the second, kilogramme and metre;

    [IERS](https://www.iers.org/IERS/EN/Home/home_node.html) is responsible for tracking Earth's rotation with respect to the stars and the Sun, and declares when leap seconds should be introduced into UTC so that the Gregorian Calendar maintains consistency with the Earth's rotation with respect to the Sun, to a precision of better than one second. This potential discrepancy is because the second is now defined by atomic clocks rather than a fraction of the rotation period of the Earth.

    [MISB Moving Imagery Standards Board](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_(MISB).html) Processing of moving imagery often needs high precision coordinated time and Chapter 6 in this document defines good or best practice.

    [IETF](https://www.ietf.org/) has several RFCs that are about time, such as the RFC3339 above, the [NTP Network Time Protocol](https://www.rfc-editor.org/rfc/rfc5905.html) and the recently proposed [TZif Time Zone Information Format](https://datatracker.ietf.org/doc/html/rfc8536).

1. Examples of good and bad practice:
    See [MISB Motion Imagery Handbook, Chapter 6](https://nsgreg.nga.mil/doc/view?i=5470).

1. Examples or catalogue of temporal systems:
    See [Wikipedia List of Calendars](https://en.wikipedia.org/wiki/List_of_calendars) and [Current Time Standards](https://en.wikipedia.org/wiki/Time_standard)

1. Useful [Snippets](https://github.com/opengeospatial/Temporal-Abstract-Spec/wiki/Useful-Info) that may not have made it into the Abstract Conceptual Model for time

## Time Scales and Calendars
All defined timescales and calendars, as they are based on physical devices, have a temporal scope; That is, a time interval for which they are valid. Outside of the this interval, people may still choose to use that temporal reference system, but with indeterminate accuracy and precision, and no obvious methods of determining them.    

### Registering Temporal CRSs and Calendars

#### Simple Temporal CRS form for registration

Clearly specified and determined datum (epoch)

May be absolute (E.g. specified in UTC or TAI)

Or relative (start of ice core, start of Tiglathpileser III’s reign)

Well defined and named unit of duration

Well defined directions (+ and -)

Normal arithmetic

No missing or extra years, seconds, etc

There is a value of zero at the datum

There may be ‘earliest’ or ‘latest’ practical values

Sensible CRS name

Passes OGC-NA criteria

URI scheme

Has convincing use case to be separate from existing CRSs

### Some existing Coordinate reference systems in OGC NA

http://www.opengis.net/def/crs/OGC/0/AnsiDate 

http://www.opengis.net/def/crs/OGC/0/ChronometricGeologicTime

http://www.opengis.net/def/crs/OGC/0/JulianDate

http://www.opengis.net/def/crs/OGC/0/TruncatedJulianDate

http://www.opengis.net/def/crs/OGC/0/UnixTime

### Coordinate system axes:

http://www.opengis.net/def/axis/OGC/0/days 

http://www.opengis.net/def/axis/OGC/0/mya

http://www.opengis.net/def/axis/OGC/0/seconds 

### Datums:

http://www.opengis.net/def/datum/OGC/0/AnsiDateDatum - days elapsed from 24-Nov-4714 BC (12h00 UTC), proleptic Gregorian calendar

http://www.opengis.net/def/datum/OGC/0/JulianDateDatum

http://www.opengis.net/def/datum/OGC/0/TruncatedJulianDateDatum

http://www.opengis.net/def/datum/OGC/0/UnixTimeDatum

http://www.opengis.net/def/datum/OGC/0/YearZeroDatum

----




