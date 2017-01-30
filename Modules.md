-   [DateTime Project Modules](#DateTime_Project_Modules_-0)
    -   [Base Modules](#Base_Modules_-1)
    -   [Formatting and Parsing
        Modules](#Formatting_and_Parsing_Modules_-2)
    -   [Calendar Modules](#Calendar_Modules_-3)
    -   [Event Modules](#Event_Modules_-4)
    -   [Business/Fiscal](#BusinessFiscal_-5)
    -   [Other Modules](#Other_Modules_-6)
-   [Friendly Modules](#Friendly_Modules_-7)
-   [Confusing Modules](#Confusing_Modules_-8)
-   [Astronomical Calendar Related Modules](#Astronomical_Calendar_Related_Modules_-9)

### DateTime Project Modules

This list is pretty out of date at the moment. For a more complete list,
trying [Searching CPAN for "datetime"](http://search.cpan.org/search?query=datetime&mode=dist).

The old list ...

#### Base Modules

-   [DateTime.pm](http://search.cpan.org/dist/DateTime/) (Dave Rolsky
    and others) - a base datetime object representing the
    Gregorian calendar. Also includes DateTime::Duration
    and DateTime::Infinite.
-   [DateTime::Locale](http://search.cpan.org/dist/DateTime-Locale/)
    (Richard Evans and Dave Rolsky) - modules for handling localization.
    Designed to work in conjunction with DateTime.pm.
-   [DateTime::TimeZone](http://search.cpan.org/dist/DateTime-TimeZone/)
    (Dave Rolsky) - modules for handling time zones. Designed to work in
    conjunction with DateTime.pm.
-   [DateTime::Set](http://search.cpan.org/dist/DateTime-Set/) (Flavio
    Glock and Dave Rolsky) - a class for representing sets of
    datetime objects. Also includes DateTime::Span
    and DateTime::SpanSet.
-   [DateTime::Incomplete](http://search.cpan.org/dist/DateTime-Incomplete/)
    (Flavio Glock) - a class for representing incomplete datetime
    objects, where not all of the elements of the datetime are known.

#### Formatting and Parsing Modules

##### General Formatting/Parsing

-   [DateTime::Format::CLDR](http://search.cpan.org/dist/DateTime-Format-CLDR/)
    (MaroÃ…Â¡ KollÃƒÂ¡r) - parse and format CLDR time patterns
-   [DateTime::Format::Duration](http://search.cpan.org/dist/DateTime-Format-Duration/)
    (Rick Measham) - format and parse durations with strftime/strptime
    style patterns.
-   [DateTime::Format::Epoch](http://search.cpan.org/dist/DateTime-Format-Epoch/)
    (Eugene van der Pijll) - translates DateTime objects to and from
    "seconds since the epoch", much more comprehensively than
    DateTime.pm itself does.
-   [DateTime::Format::Excel](http://search.cpan.org/dist/DateTime-Format-Excel/)
    (Iain Truskett) - parses and formats Excel dates.
-   [DateTime::Format::HTTP](http://search.cpan.org/dist/DateTime-Format-HTTP/)
    (Iain Truskett) - parses and formats dates uses the HTTP::Date
    module, which can parse a number of common datetime formats.
-   [DateTime::Format::ICal](http://search.cpan.org/dist/DateTime-Format-ICal/)
    (Dave Rolsky) - parses and formats the iCal datetime and
    duration formats.
-   [DateTime::Format::ISO8601](http://search.cpan.org/dist/DateTime-Format-ISO8601/)
    (Joshua Hoblitt) - parses datetimes in various ISO8601 formats.
-   [DateTime::Format::Japanese](http://search.cpan.org/dist/DateTime-Format-Japanese/)
    (Daisuke Maki) - parses and formats datetime in Japanese.
-   [DateTime::Format::Mail](http://search.cpan.org/dist/DateTime-Format-Mail/)
    (Iain Truskett) - parses and formats RFC 2822 and RFC 822 (the
    email RFCs) style times.
-   [DateTime::Format::Natural](http://search.cpan.org/dist/DateTime-Format-Natural/)
    (Steven Schubiger) - parses natural language dates, much like
    [Date::Manip](http://search.cpan.org/dist/Date-Manip/).
-   [DateTime::Format::Strptime](http://search.cpan.org/dist/DateTime-Format-Strptime/)
    (Rick Measham) - implements strptime() for the DateTime project.
-   [DateTime::Format::W3CDTF](http://search.cpan.org/dist/DateTime-Format-W3CDTF/)
    (Kellan Elliot-McCrea) - parses and formats the W3CDTG
    datetime strings.
-   [DateTime::Format::WindowsFileTime](http://search.cpan.org/dist/DateTime-Format-WindowsFileTime/)
    (Jim Garvin) - parses and formats the "Windows File Time"
    hex strings.

##### Database Formatting/Parsing

-   [DateTime::Format::DBI](http://search.cpan.org/dist/DateTime-Format-DBI/)
    (Claus FÃƒÂ¤rber) - given a DBI handle, picks the appropriate
    formatting module for the handle.
-   [DateTime::Format::MySQL](http://search.cpan.org/dist/DateTime-Format-MySQL/)
    (Dave Rolsky) - parses and formats dates in the formats output
    by MySQL.
-   [DateTime::Format::Pg](http://search.cpan.org/dist/DateTime-Format-Pg/)
    (Claus FÃƒÂ¤rber) - parses and formats dates, times, and intervals
    in the formats output by Postgres.

##### Compatibility Formatting/Parsing

-   [DateTime::Format::DateManip](http://search.cpan.org/dist/DateTime-Format-DateManip/)
    (Ben Bennett) - translates
    [Date::Manip](http://search.cpan.org/dist/Date-Manip/) parseable
    strings to and from DateTime and DateTime::Duration objects.
-   [DateTime::Format::DateParse](http://search.cpan.org/dist/DateTime-Format-DateParse/)
    (Joshua Hoblitt) - translates
    [Date::Parse](http://search.cpan.org/dist/Date-Parse/) parseable
    strings into DateTime objects.

##### Fun Formatting/Parsing

-   [DateTime::Format::Baby](http://search.cpan.org/dist/DateTime-Format-Baby/)
    (Rick Measham, adapted from code by Abigail) - formats datetimes
    for babies.
-   [DateTime::Format::Bork](http://search.cpan.org/dist/DateTime-Format-Bork/)
    (Joshua Hoblitt) - formats datetimes for that guy from The
    Muppet Show.
-   [DateTime::Format::IBeat](http://search.cpan.org/dist/DateTime-Format-IBeat/)
    (Iain Truskett) - parses and formats ".beat" times.
-   [DateTime::Format::Roman](http://search.cpan.org/dist/DateTime-Format-Roman/)
    (Eugene van der Pijll) - formats dates using the Roman style. What
    have the Romans ever done for us?

##### Formatting/Parsing Framework

-   [DateTime::Format::Builder](http://search.cpan.org/dist/DateTime-Format-Builder/)
    (Iain Truskett) - support code for creating DateTime::Format modules
    or one-off parser objects.

#### Calendar Modules

-   [DateTime::Calendar::Chinese](http://search.cpan.org/dist/DateTime-Calendar-Chinese/)
    (Daisuke Maki) - the Chinese calendar.
-   [DateTime::Calendar::Christian](http://search.cpan.org/dist/DateTime-Calendar-Christian/)
    (Eugene van der Pijll) - the combined Julian/Gregorian calendar. The
    reform date is user-settable, so it is capable of representing the
    historical Western calendar for any location.
-   [DateTime::Calendar::Coptic](http://search.cpan.org/dist/DateTime-Calendar-Coptic/)
    (Daniel Yacob) - the Coptic calendar. Also
    includes DateTime::Calendar::CopticEthiopic.
-   [DateTime::Calendar::Discordian](http://search.cpan.org/dist/DateTime-Calendar-Discordian/)
    (Jaldhar H. Vyas) - the Discordian calendar.
-   [DateTime::Calendar::FrenchRevolutionary](http://search.cpan.org/dist/DateTime-Calendar-FrenchRevolutionary/)
    (Jean Forget) - the French Revolutionary calendar.
-   [DateTime::Calendar::Hebrew](http://search.cpan.org/dist/DateTime-Calendar-Hebrew/)
    (Steven Weinberger) - the Hebrew calendar.
-   [DateTime::Calendar::Hijri](http://search.cpan.org/dist/DateTime-Calendar-Hijri/)
    (Eugene van der Pijll) - a thin wrapper around
    [Date::Hijri](http://search.cpan.org/dist/Date-Hijri/). Discussion
    on the datetime list suggests that this module is not very accurate.
    Future versions may a different algorithm.
-   [DateTime::Calendar::Japanese](http://search.cpan.org/dist/DateTime-Calendar-Japanese/)
    (Daisuke Maki) - the Japanese calendar.
-   [DateTime::Calendar::Julian](http://search.cpan.org/dist/DateTime-Calendar-Julian/)
    (Eugene van der Pijll) - the Julian calendar.
-   [DateTime::Calendar::Mayan](http://search.cpan.org/dist/DateTime-Calendar-Mayan/)
    (Joshua Hoblitt) - the Mayan Long Count calendar.
-   [DateTime::Calendar::Pataphysical](http://search.cpan.org/dist/DateTime-Calendar-Pataphysical/)
    (Eugene van der Pijll) - the Pataphysical calendar, an artificial
    calendar that has 13 months of 29 days each.
-   [DateTime::Fiction::JRRTolkien::Shire](http://search.cpan.org/dist/DateTime-Fiction-JRRTolkien-Shire/)
    (Tom Braun) - the calendar used by those nasty hobbitses.

#### Event Modules

-   [DateTime::Event::Cron](http://search.cpan.org/dist/DateTime-Event-Cron/)
    (Matt Sisk) - generates recurrences from cron lines/files.
-   [DateTime::Event::Easter](http://search.cpan.org/dist/DateTime-Event-Easter/)
    (Rick Measham) - calculates Easter events (Easter Sunday, Palm
    Thursday, etc.) for both Western churches and the Eastern
    Orthodox church.
-   [DateTime::Event::ICal](http://search.cpan.org/dist/DateTime-Event-ICal/)
    (Flavio Glock) - create recurrences in the same way as iCal.
-   [DateTime::Event::NameDay](http://search.cpan.org/dist/DateTime-Event-NameDay/)
    (Ben Bennett) - get day names by date or name for various countries.
-   [DateTime::Event::Random](http://search.cpan.org/dist/DateTime-Event-Random/)
    (Flavio Glock) - create sets of random datetimes.
-   [DateTime::Event::Recurrence](http://search.cpan.org/dist/DateTime-Event-Recurrence/)
    (Flavio Glock) - a convenient interface for generating sets to
    represent various types of recurrences, such as monthly, daily, etc.
-   [DateTime::Event::Sunrise](http://search.cpan.org/dist/DateTime-Event-Sunrise/)
    (Ron Hill) - calculates sunrise and sunset for places around
    the world.
-   [DateTime::Event::Zodiac](http://search.cpan.org/dist/DateTime-Event-Zodiac/)
    (Maros Kollar) - calculates (astronomically correct) zodiac signs

#### Business/Fiscal

-   [DateTime::Fiscal::Retail454](http://search.cpan.org/dist/DateTime-Fiscal-Retail454/)
    (Jim Bacon) - Provides methods to implement and manipulate 4-5-4
    calendars and events.
-   [DateTime::Fiscal::Year](http://search.cpan.org/dist/DateTime-Fiscal-Year/)
    (Jesse Shy) - provides calculations for things like "quarter of the
    fiscal year".

#### Other Modules

-   [DateTime::Functions](http://search.cpan.org/dist/DateTime-Functions/)
    (Autrijus Tang) - a procedural interface for DateTime constructors.
-   [DateTime::HiRes](http://search.cpan.org/dist/DateTime-HiRes/)
    (Joshua Hoblitt) - provides a single method,
    DateTime::HiRes-&gt;now(), that uses Time::HiRes::time() to get the
    current epoch value as a floating point number.
-   [DateTime::LazyInit](http://search.cpan.org/dist/DateTime-LazyInit/)
    (Rich Measham) - an object with a very quick constructor that
    provides a small part of the DateTime.pm API, inflating into a real
    DateTime.pm object as needed .
-   [DateTime::TimeZone::Alias](http://search.cpan.org/dist/DateTime-TimeZone-Alias/)
    (Joshua Hoblitt) - allows you to create and remove arbitrary aliases
    to time zones. This functionality may be integrated into
    DateTime::TimeZone in the future.
-   [DateTime::TimeZone::LMT](http://search.cpan.org/dist/DateTime-TimeZone-LMT/)
    (Rick Measham) - a time zone class for local mean time offsets.
-   [DateTime::TimeZone::TAI](http://search.cpan.org/dist/DateTime-TimeZone-TAI/)
    (Eugene van der Pjill) - implements support for TAI as a timezone.

### Friendly Modules

Modules that are not officially part of the DateTime suite but which
play nice with it in some way.

-   [Class::DBI::Plugin::DateTime](http://search.cpan.org/dist/Class-DBI-Plugin-DateTime/)
-   [Data::FormValidator::Constraints::DateTime](http://search.cpan.org/dist/Data-FormValidator-Constraints-DateTime/)
-   [Data::iCal::DateTime](http://search.cpan.org/dist/Data-iCal-DateTime/)
-   [HTML::CalendarMonth](http://search.cpan.org/dist/HTML-CalendarMonth/)
-   [Rose::DateTime](http://search.cpan.org/dist/Rose-DateTime/)
-   [Sort::Key::DateTime](http://search.cpan.org/dist/Sort-Key-DateTime/)
-   [Template::Plugin::DateTime](http://search.cpan.org/dist/Template-Plugin-DateTime/)
    (Daisuke Maki) - a Template Toolkit plugin for DateTime.pm objects.
-   [Time::Format](http://search.cpan.org/dist/Time-Format/)

### Confusing Modules

There are a few modules that start with "DateTime::" that are not trying
to be part of the DateTime suite:

-   [DateTime::BusinessHours](http://search.cpan.org/dist/DateTime-BusinessHours/)
-   [DateTime::Cron::Simple](http://search.cpan.org/dist/DateTime-Cron-Simple/)
-   [DateTime::Precise](http://search.cpan.org/dist/DateTime-Precise/) -
    predates the Perl DateTime project - GPS weeks, seconds and days and
    subsecond precision
-   [DateTime::Format::Flexible](http://search.cpan.org/dist/DateTime-Format-Flexible/) -
    largely a subset of
    [DateTime::Format::Natural](http://search.cpan.org/dist/DateTime-Format-Natural/),
    and not recommended. Use
    [DateTime::Format::Natural](http://search.cpan.org/dist/DateTime-Format-Natural/)
    instead (and submit patches to improve its parsing if needed ;)

### Astronomical Calendar Related Modules

-   The following modules are on CPAN, but they are slow and many times
    produced incorrect behavior. There is work going on to replace these
    with a better module
    [DateTime::Astro](http://search.cpan.org/dist/DateTime-Astro). If
    you would like to help, please visit the [github project
    page](http://github.com/lestrrat/DateTime-Astro).

-   [DateTime::Event::Chinese](http://search.cpan.org/dist/DateTime-Event-Chinese/)
    (Daisuke Maki) - calculates events in the Chinese calendar.
-   [DateTime::Event::Lunar](http://search.cpan.org/dist/DateTime-Event-Lunar/)
    (Daisuke Maki) - calculates lunar events.
-   [DateTime::Event::SolarTerm](http://search.cpan.org/dist/DateTime-Event-SolarTerm/)
    (Daisuke Maki) - calculates solar term events.
-   [DateTime::Util::Astro](http://search.cpan.org/dist/DateTime-Util-Astro/)
    (Daisuke Maki) - provides functions for calculating various
    astronomical events that are needed for some calendars.
-   [DateTime::Util::Calc](http://search.cpan.org/dist/DateTime-Util-Calc/)
    (Daisuke Maki) - a utility module for calculations that are needed
    for some calendars.

