    /// <summary>
    /// RMC - Recommended minimum specific GPS/Transit data
    ///    RMC,225446,A,4916.45,N,12311.12,W,000.5,054.7,191194,020.3,E*68
    ///       225446       Time of fix 22:54:46 UTC
    ///       A            Navigation receiver warning A = OK, V = warning
    ///       4916.45,N Latitude 49 deg. 16.45 min North
    ///       12311.12,W Longitude 123 deg. 11.12 min West
    ///       000.5        Speed over ground, Knots
    ///       054.7        Course Made Good, True
    ///       191194       Date of fix  19 November 1994
    ///       020.3,E Magnetic variation 20.3 deg East
    ///       *68          mandatory checksum
    ///       
    /// or with extra mode indicator
    ///  $GNRMC,143718.00,A,4513.13793,N,01859.19704,E,0.050,,290719,,,A
    /// http://navspark.mybigcommerce.com/content/NMEA_Format_v0.1.pdf
