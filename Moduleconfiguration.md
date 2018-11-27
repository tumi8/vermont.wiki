# Vermont Module Configuration

## Table of Contents
   * [CryptoPanPrefix](#cryptopanprefix)
   * [FpaPcapExporter](#fpapcapexporter)
   * [FpaPacketGenerator](#fpapacketgenerator)
   * [FrontPayloadSigMatcher](#frontpayloadsigmatcher)
   * [HostStatistics](#hoststatistics)
   * [IdmefExporter](#idmefexporter)
   * [IpfixAggregator](#ipfixaggregator)
   * [IpfixCollector](#ipfixcollector)
   * [IpfixCsExporter](#ipfixcsexporter)
   * [IpfixExporter](#ipfixexporter)
   * [IpfixDbReader](#ipfixdbreader)
   * [IpfixDbWriter](#ipfixdbwriter)
   * [IpfixFileWriter](#ipfixfilewriter)
   * [IpfixNetflowExporter](#ipfixnetflowexporter)
   * [IpfixReceiverFile](#ipfixreceiverfile)
   * [IpfixPayloadWriter](#ipfixpayloadwriter)
   * [IpfixPrinter](#ipfixprinter)
   * [IpfixQueue](#ipfixqueue)
   * [IpfixSampler](#ipfixsampler)
   * [Observer](#observer)
   * [P2PDetector](#p2pdetector)
   * [PacketFilter](#packetfilter)
   * [PacketQueue](#packetqueue)
   * [PacketAggregator](#packetaggregator)
   * [PacketIdmefReporter](#packetidmefreporter)
   * [PcapExporterFile](#pcapexporterfile)
   * [PcapExporterPipe](#pcapexporterpipe)
   * [PsampExporter](#psampexporter)
   * [RecordAnonymizer](#recordanonymizer)
   * [SensorManager](#sensormanager)
   * [TrwPortscanDetector](#trwportscandetector)
   * [FlowLenAnalyzer](#flowlenanalyzer)
   * [NetflowV9Converter](#netflowv9converter)

## CryptoPanPrefix 
This module is a submodule for the RecordAnonymizer mentioned above. It implements a modified version of the CryptoPan anonymization method. 
The following only applies if the IP address passing through the module matches a subnet configured in the configuration file - elsewise the address is skipped:
The IP address is split into a network and host identifier according to the specified CIDR, i.e. the CIDR represents the number of bits belonging to the network part. 
After this splitting is done, only the host part of the IP address is anonymized with the basic CryptoPan algorithm. In a second step, the network part is replaced with the preconfigured subnet given in the configuration file in the **to** field. As seen below, multiple mappings are possible.

* Input type: IpfixRecord
* Output type: IpfixRecord


**Example configuration**
    
    <anonRecord id="3">
        <anonField>
            <anonMethod>CryptoPanPrefix</anonMethod>
            <anonIE>
                <ieName>destinationIPv4Address</ieName>
            </anonIE>
           <anonParam>12345678901234567890123456789013</anonParam>
           <mappingList>
               <subnet cidr="24">
                    <from>192.44.88.0</from>
                    <to>222.222.222.0</to>
               </subnet>
               <subnet cidr="16">
                    <from>119.152.0.0</from>
                    <to>111.111.0.0</to>
               </subnet>
           </mappingList>
        </anonField>
        <copyMode>false</copyMode>
        <next>5</next>
    </anonRecord>

**Parameters:**
<table>
<tr>
<td><b>Element name</b></td>
<td><b>Default value</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>subnet</td>
<td>none</td>
<td>The element subnet must include the attribute cidr</td>
</tr>
<tr>
<td>from</td><td> none </td><td>Subnet to be anonymized</td>
</tr>
<tr>
<td>to</td><td>none</td><td>Assigned Subnet ID</td>
</tr>
</table>

## FpaPcapExporter

Expects IPFIX data records with FPA (Front Payload Aggregation, field IPFIX_ETYPE_frontPayload) or DPA (Dialog-based Payload Aggregation) data elements. This module then creates one/two packet per flow (unidirectional/bidirectional flow) and writes the packets into a PCAP file.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**
    <fpaPcapExporter id="5">
        <filename>pcap.dump</filename>
        <snaplen>2048</snaplen>
    </fpaPcapExporter>

**Parameters:**
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>filename</td><td>none</td><td>Filename of PCAP file that is to be created.</td></tr>
<tr><td>snaplen</td><td>PCAP_MAX_CAPTURE_LENGTH</td><td>Maximum packet size in PCAP file. Default value is specified at compile time.</td>
</table>


## FpaPacketGenerator 

Expects IPFIX data records with FPA (Front Payload Aggregation, field IPFIX_ETYPE_frontPayload) or DPA (Dialog-based Payload Aggregation) data elements. This module then creates one/two packet per flow (unidirectional/bidirectional flow) and forwards raw packets to the next module.

* Input type: IpfixRecord
* Output type: Packet

**Example configuration:**
    <fpaPacketGenerator id="5">
        <next>6</next>
    </fpaPcapExporter>

**Parameters:**
There are no parameters available!

## FrontPayloadSigMatcher

Matches flow records containing a front payload field (IPFIX_ETYPE_frontPayload) to signature files in the specified directory. Each signature file includes the tokens (or signature substrings) the payload is searched for. Each token is associated with a support value. The support values of all matching tokens are summed up and the result is compared against a threshold. The module reports a matching signature if the sum of the support values is equal or larger than the threshold.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <frontPayloadSigMatcher id="9">
        <signaturedir>./signatures</signaturedir>
    </frontPayloadSigMatcher>

Parameters:
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>signaturedir</td><td>none</td><td>Directory that contains signature rule files.</td></tr>
</table>

**Example signature file matching FTP traffic**

    SIGNATUREID
    FTP
    TOKEN
    FTP
    SUPPORT
    0.50000
    TOKEN
    220
    SUPPORT
    0.50000
    THRESHOLD
    1.0

**Signature file keywords:**
<table>
<tr><td><b>Keyword</b></td><td><b>The line(s) following this keyword are interpreted as...</b></td></tr>  
<tr><td>SIGNATUREID</td><td>string which identifies the signature. If omitted, the name of the signature file is used as identifier.</td></tr>
<tr><td>TOKEN</td><td>signature substring to be matched. The substring may span multiple lines. Lines must not start with any keyword.</td></tr>
<tr><td>SUPPORT</td><td>decimal support value of the preceding token. </td></tr>
<tr><td>THRESHOLD</td><td>decimal threshold value of the signature.</td></tr>
</table>

## HostStatistics

Receives flow records and counts all bytes that were transferred by all hosts in the specified subnet. On reconfiguration, the byte sums and corresponding IP addresses are written to the file specified in element 'logPath'.
Attention: This code is alpha status and may be quite slow.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <hostStatistics id="9">
        <subnet>192.168.0.0/16</subnet>
        <addrFilter>src</addrFilter>
        <logPath>hoststats.log</logPath>
        <logInterval>10</logInterval>
    </frontPayloadSigMatcher>

**Parameters**:

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>subnet</td><td>none</td><td>IP subnet with all hosts that need to be analyzed. IP 4-tuple notation with subnet mask specified in bits.</td></tr>
<tr><td>addrFilter</td><td>none</td><td>Specifies which IP address fields are used for the IP filter (specified in element 'subnet'). 'src' for the source IP, 'dst' for the destination IP, 'both' for both IP addresses.</td></tr>
<tr><td>logPath</td><td>none</td><td>File, where statistics are saved.</td></tr>
<tr><td>logInterval</td><td>10</td><td>Interval in seconds, when statistics are exported. ATTENTION: currently not in use.</td></tr>
</table>


## IdmefExporter

Exports incoming IDMEF messages to the external perl script idmefsender.pl which sends it over the network to a specified URL.

* Input type: IdmefMessage
* Output type: none

**Example configuration:**

    <idmefExporter id="9">
        <sendurl>http://localhost</sendurl>
        <destdir>idmef_work</destdir>
    </idmefExporter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>sendurl</td><td>none</td><td>Destination URL where IDMEF messages must sent to.</td></tr>
<tr><td>destdir</td><td>idmef_work</td><td>Directory, where IDMEF messages are temporary stored. There they are picked up by the external perl script ''idmefsender.pl'' in directory ''/tools''.</td></tr>
</table> 

## IpfixAggregator

Aggregates incoming IPFIX flows according to specified parameters. Configuration is similar to module PacketAggregator.

* Input type: IpfixRecord
* Output type: IpfixRecord

**Example configuration:**

    <ipfixAggregator id="6">
	<rule>
		<templateId>998</templateId>
		<biflowAggregation>1</biflowAggregation>				
		<flowKey>
			<ieName>sourceIPv4Address</ieName>
		</flowKey>
		<flowKey>
			<ieName>destinationIPv4Address</ieName>
		</flowKey>
		<flowKey>
			<ieName>protocolIdentifier</ieName>
		</flowKey>
		<flowKey>
			<ieName>sourceTransportPort</ieName>
		</flowKey>
		<flowKey>
			<ieName>destinationTransportPort</ieName>
		</flowKey>
		<nonFlowKey>
			<ieName>flowStartMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>flowEndMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>octetDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>packetDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>tcpControlBits</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>revflowStartMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>revflowEndMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>revoctetDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>revpacketDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>revtcpControlBits</ieName>
		</nonFlowKey>			
	</rule>
	<expiration>
		<inactiveTimeout unit="sec">1</inactiveTimeout>
		<activeTimeout unit="sec">1</activeTimeout>
	</expiration>
	<pollInterval unit="msec">1000</pollInterval>
	<next>4</next>
    </ipfixAggregator>				

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>rule</td><td>none</td><td>Specifies a rule according to which is aggregated. More than one rule may be specified per aggregator. </td></tr>
<tr><td>biflowAggregation</td><td>0</td><td>Specifies if biflow aggregation is to be performed (0=no biflow, 1=biflow). Only valid in IpfixAggregator. To accomodate biflow information elements, Vermont-specific enterprise type ids were specified: revFlowStartMilliSeconds, revFlowEndMilliSeconds, revFlowStartSeconds, revFlowEndSeconds, revOctetDeltaCount, revPacketDeltaCount and revTcpControlBits. </td></tr>
<tr><td>templateId</td><td>none</td><td>Template ID (optional). </td></tr>
<tr><td>flowKey</td><td>none </td><td>Flow key information element - flows are aggregated according to those keys. </td></tr>
<tr><td>nonFlowKey</td><td>none</td><td>Non-flow key information element - those IEs are aggregated. </td></tr>
<tr><td>ieName</td><td>none</td><td>name of the IE. </td></tr>
<tr><td>modifier</td><td>none</td><td>Optional field modifier for flow key IEs ("discard", "mask/X"). </td></tr>
<tr><td>match</td><td>0</td><td>Optional flow key filter for protocol identifier ("TCP", "UDP", "ICMP", or IANA number), IP addresses ("A.B.C.D/M"), port numbers (separated by ",", port range "A:B"), TCP control bits ("FIN", "SYN", "RST", "PSH", "ACK", "URG", separated by ",").<td></tr>
<tr><td>inactiveTimeout</td><td>0 </td><td>Expiration timeout for idle/inactive flows.</td></tr>
<tr><td>activeTimeout</td><td>0</td><td>Periodic expiration timeout for long-lasting flows (typically larger than inactiveTimeout).</td></tr>
<tr><td>pollInterval</td><td>10s</td><td>Length of interval when flows should be exported to next module.</td></tr>
<tr><td>hashtableBits</td><td>17</td><td>Length of hashtable used for aggregation in bits. The resulting hashtable will have a size of ''2^hashtableBits''.</td></tr>
</table>

## IpfixCollector

Receives IPFIX records from the network and imports them into Vermont.

* Input type: none
* Output type: IpfixRecord

**Example configuration:**

    <ipfixCollector>
	<cert>configs/example_certs/collector_cert.pem</cert>
	<key>configs/example_certs/collector_key.pem</key>
	<CAfile>configs/example_certs/vermontCA.pem</CAfile>
	<CApath>/etc/ssl/certs</CApath>

	<listener>
		<ipAddress>0.0.0.0</ipAddress>
		<transportProtocol>DTLS_OVER_UDP</transportProtocol>
		<port>4740</port>
		<peerFqdn>exporter.example.com</peerFqdn>
	</listener>
	<udpTemplateLifetime>300</udpTemplateLifetime>
    </ipfixCollector>


**Parameters: **
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>listener </td><td>  none  </td><td> Specifies a port on which to listen on for IPFIX data.</td></tr>
<tr><td>ipAddress </td><td> none  </td><td> IP address at which collector receives IPFIX Messages. If not given, collector receives at all local addresses.</td></tr>
<tr><td>transportProtocol </td><td>  none  </td><td> SCTP, UDP, DTLS_OVER_SCTP or DTLS_OVER_UDP</td></tr>
<tr><td>port </td><td>  4739 for insecure, 4740 for secure connections i.e. DTLS  </td><td> Port on which Vermont listenes for incoming IPFIX flows.</td></tr>
<tr><td><b>UDP specific</b></td></tr>
<tr><td>udpTemplateLifetime </td><td>  70  </td><td> Seconds after which templates received from UDP exporters are expired. A value of 0 means that templates never expire.</td></tr>
<tr><td><b>DTLS specific</b></td></tr>
<tr><td>cert </td><td>  (none)  </td><td> See [[IpfixExporter|ModuleConfiguration#IpfixExporter]] for details.</td></tr>
<tr><td>key </td><td> (none)  </td><td> See [[IpfixExporter|ModuleConfiguration#Ipfixexporter]] for details.</td></tr>
<tr><td>CAfile </td><td> (none)  </td><td> See [[IpfixExporter|ModuleConfiguration#IpfixExporter]] for details.</td></tr>
<tr><td>CApath </td><td> (none)  </td><td> See [[IpfixExporter|ModuleConfiguration#IpfixExporter]] for details.</td></tr>
<tr><td>peerFqdn </td><td>(none)  </td><td> See [[IpfixExporter|ModuleConfiguration#IpfixExporter]] for details.</td></tr>
</table>

## IpfixCsExporter

Writes IPFIX data records to a local disk using the CarmentiS file format. The module recieves Ipfix packets, caches them and writes them as a chunk to disk.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <ipfixCsExporter id="27">
       <filenamePrefix>carmentis_</filenamePrefix>
       <destinationPath>/tmp/carmentis</destinationPath>
       <maxFileSize>20480</maxFileSize>
       <maxChunkBufferTime>300</maxChunkBufferTime>
       <maxChunkBufferRecords>50000</maxChunkBufferRecords>  
       <maxFileCreationInterval>1500</maxFileCreationInterval>
       <exportMode>1</exportMode>
    </ipfixCsExporter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>filenamePrefix </td><td>  none  </td><td> Prefix to each file.</td></tr>
<tr><td>destinationPath </td><td>  none   </td><td> Output directory for data files.</td></tr>
<tr><td>maxFileSize </td><td>  none   </td><td> Maximum size of one exported file.</td></tr>
<tr><td>maxChunkBufferTime </td><td>  none </td><td>  Maximum time in seconds until a chunk will be written.</td></tr>
<tr><td>maxChunkBufferRecords </td><td>  none </td><td> Maximum records per chunk.</td></tr>
<tr><td>maxFileCreationInterval </td><td>  none  </td><td> Maximum time in seconds until the currently opened file will be written and a new one opened.</td></tr>
<tr><td>exportMode </td><td>  none  </td><td> Sets a flag inside the exported data which privacy level the packets have. 0=plain; 1=anonymized; 2=pseudonymized </td></tr>
</table>

## IpfixExporter 

Exports internal IPFIX records to the network. The transport protocols UDP and SCTP including their secure counterparts i.e. DTLS over UDP and DTLS over SCTP are supported. The OpenSSL library is required for DTLS. At the time of writing, DTLS over **SCTP** is only available on the FreeBSD platform. To make DTLS over SCTP work, you have to apply the patches from http://sctp.fh-muenster.de/ to OpenSSL.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <ipfixExporter id="7">
        <templateRefreshInterval>10</templateRefreshInterval>
        <maxRecordRate>5000</maxRecordRate>
        <sctpDataLifetime unit="msec">10000</sctpDataLifetime>
        <sctpReconnectInterval unit="sec">30</sctpReconnectInterval>
        <cert>configs/example_certs/exporter_cert.pem</cert>
        <key>configs/example_certs/exporter_key.pem</key>
        <CAfile>configs/example_certs/vermontCA.pem</CAfile>
        <CApath>/etc/ssl/certs</CApath>
        <dtlsMaxConnectionLifetime unit="sec">10</dtlsMaxConnectionLifetime>

        <collector>
            <ipAddressType>4</ipAddressType>
            <ipAddress>127.0.0.1</ipAddress>
            <port>1500</port>
            <transportProtocol>DTLS_OVER_UDP</transportProtocol>
            <peerFqdn>collector.example.com</peerFqdn>
            <mtu>1492</mtu>
        </collector>
    </ipfixExporter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td></b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>observationDomainId </td><td>  0  </td><td> Observation Domain ID of the exporter.</td></tr>
<tr><td>templateRefreshInteval </td><td>  20s  </td><td> Interval for periodic sending of templates. Applies only to UDP.</td></tr>
<tr><td>ipAddress </td><td>  none  </td><td> The collector's IPv4 or IPv6 address. Host names i.e. FQDNs are not accepted.</td></tr>
<tr><td>transportProtocol </td><td>  none  </td><td> SCTP, UDP, DTLS_OVER_SCTP or DTLS_OVER_UDP</td></tr>
<tr><td>port </td><td>  4739 for insecure, 4740 for secure connections i.e. DTLS  </td><td> Port number of the collector.</td></tr>
<tr><td>maxRecordRate </td><td>  0  </td><td> Maximum number of flow records per second sent to collector. A value of 0 disables record sending limitations. The Exporter will then send records at maximum speed.</td></tr>
<tr><td><b>UDP specific</b></td></tr>
<tr><td>mtu </td><td>  0 (PMTU discovery)  </td><td> The Path Maximum Transmission Unit (PMTU) that should be assumed when creating IPFIX Messages. If set to 0, PMTU discovery will be used to determine a PMTU estimate. This works currently only on Linux. In case the platform does not provide comprehensive PMTU discovery support (e.g., FreeBSD), a conservative default value (1400) is used, which might lead to suboptimal performance. You should, therefore, manually set the PMTU if you are using a platform other than Linux.</td></tr>
<tr><td><b>SCTP specific</b></td></tr>
<tr><td>sctpDataLifetime </td><td>  10000ms  </td><td> Lifetime of SCTP messages carrying Data Records. SCTP's partial reliablity (i.e. PR-SCTP) policy "timed reliability" as defined in [[RFC3758|http://www.ietf.org/rfc/rfc3758.txt]] is always turned on. </td></tr>
<tr><td>sctpReconnectInterval </td><td>  30s  </td><td> Time that the Exporter waits before reestablishing a lost connection. </td></tr>
<tr><td><b>DTLS specific</b></td></tr>
<tr><td>cert </td><td> (none)  </td><td> File containing the certificate chain used for authentication. Quote from [[OpenSSL manpage|http://www.openssl.org/docs/ssl/SSL_CTX_use_certificate.html]]: "The certificates must be in PEM format and must be sorted starting with the subject's certificate (actual client or server certificate), followed by intermediate CA certificates if applicable, and ending at the highest level (root) CA."</td></tr>
<tr><td>key </td><td>  (none)  </td><td> File containing the private key in PEM format corresponding to the certificate. If left empty, the file specified by the ''cert'' option will be searched for the private key. This allows for the private key to be stored in the same file as the certificate.</td></tr>
<tr><td>CAfile </td><td>  (none)  </td><td> A file containing one or more certificates of trusted CAs. This file has to be in PEM format.</td></tr>
<tr><td>CApath </td><td>  (none)  </td><td> A directory containing certificates of trusted CAs in PEM format. Quote from [[OpenSSL man page|http://www.openssl.org/docs/ssl/SSL_CTX_load_verify_locations.html]]: "The files each contain one CA certificate. The files are looked up by the CA subject name hash value, which must hence be available."</td></tr>
<tr><td>peerFqdn </td><td>  (none)  </td><td> The expected Fully Qualified Domain Name (FQDN) of the Collector. If set, the Collector <b>must</b> present a certificate of which either the subject's Common Name (CN) or one of the subject alternative names matches this FQDN. There is no support for wildcard matching. For the certificate verification to work, ''CAfile'' or ''CApath'' or both must be set in order to specify the locations of the root CA certificates. If ''peerFqdn'' is not set, anonymous cipher suites will be added to the list of permissible cipher suites. The identity of the peer will not be verified then. Note, that <b>no</b> DNS queries will be performed. Technically, the FQDN specified by ''peerFqdn'' does not need to resolve to an IP address.</td></tr>
<tr><td>dtlsMaxConnectionLifetime </td><td>  1 hour  </td><td>Lifetime of a DTLS over UDP connection. A new DTLS connection is initiated as soon as the lifetime is up. The old connection is replaced by the new one when the handshake is completed. This mechanism aims to overcome the dead peer problem.</td></tr>
</table>


## IpfixDbReader

Imports IPFIX flows from a MYSQL database table.

* Input type: none
* Output type: IpfixRecord

**Example configuration:**

    <ipfixDbReader id="10">
        <dbType>mysql</dbType>
        <host>127.0.0.1</host>
        <port>3306</port>
        <dbname>flows</dbname>
        <username>vermont</username>
        <password>v_password</password>
        <timeshift>true</timeshift>
        <next>12</next>
    </ipfixDbReader>

**Parameters:** 

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>dbType </td><td>  none  </td><td> Type of database. Legal values are "mysql", "postgres", "oracle" </td></tr>
<tr><td>host </td><td>  none  </td><td> Host of database. </td></tr>
<tr><td>port </td><td>  3306  </td><td> Port number of database. </td></tr>
<tr><td>dbname </td><td>  none  </td><td> Database name. </td></tr>
<tr><td>username </td><td>  none  </td><td> Username for database access.</td></tr>
<tr><td>password </td><td>  none  </td><td> Password for database access.</td></tr>
<tr><td>timeshift </td><td>  false  </td><td> Shift time stamps to current time. </td></tr>
<tr><td>fullspeed </td><td>  false  </td><td> If true, tables are read at full speed. Timeshifts are disabled. Otherwise, records are read from table approximately at the same speed as they were originally exported. </td></tr>
<tr><td>observationDomainId </td><td>  0  </td><td> Observation Domain Id assigned to the records. </td></tr>
</table>

## IpfixDbWriter

Exports IPFIX flows to a database table in a MySQL, PostgreSQL or Oracle database.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <ipfixDbWriter id="10">
    	<dbType>mysql</dbType>
        <host>127.0.0.1</host>
        <port>3306</port>
        <dbname>flows</dbname>
        <username>vermont</username>
        <password>v_password</password>
        <bufferrecords>30</bufferrecords>
        <tablePrefix>f</tablePrefix>
        <columns>
            <name>flowStartSeconds</name>
            <name>flowEndSeconds</name>
            <name>sourceIPv4Address</name>
            <name>destinationIPv4Address</name>
            <name>octetDeltaCount</name>
            <name>packetDeltaCount</name>
        </columns>
    </ipfixDbWriter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>dbType </td><td>  none  </td><td> Type of database. Legal values are "mysql", "postgres", "oracle" </td></tr>
<tr><td>useLegacyNames </td><td>  false  </td><td> Enables/Disables the use of legacy VERMONT db names. The use of the old names is hihgly discouraged</td></tr>
<tr><td>host </td><td>  none  </td><td> Host of MySQL database.</td></tr>
<tr><td>port </td><td>  3306  </td><td> Port number of database.</td></tr>
<tr><td>dbname </td><td>  none  </td><td> Database name.</td></tr>
<tr><td>username </td><td>  none  </td><td> Username for database access.</td></tr>
<tr><td>password </td><td>  none  </td><td> Password for database access.</td></tr>
<tr><td>bufferrecords </td><td>  30  </td><td> Amount of flow records to buffer until they are written to the database.</td></tr>
<tr><td>tablePrefix </td><td>  f  </td><td> Prefix of flow tables created in the database.</td></tr>
<tr><td>observationDomainId </td><td>  none  </td><td> Observation Domain Id overriding the value to the records.</td></tr>
<tr><td>name </td><td>  none   </td><td> IPFIX IE name or legacy VERMONT column name (if useLegacyNames is set to true) (see IpfixDbCommon.hpp for leagcy names currently one of "srcIP", "dstIP", "srcPort", "dstPort", "proto", "dstTos", "bytes", "pkts", "firstSwitched", "lastSwitched", "firstSwitchedMillis", "lastSwitchedMillis", "exporterID", "tcpControlBits", "revbytes", "revpkts", "revFirstSwitched", "revLastSwitched", "revFirstSwitchedMillis", "revLastSwitchedMillis", "revTcpControlBits", "maxPacketGap")</td></tr>
</table>

## IpfixFileWriter

Dumps ipfix messages into data files. 

* Input type: IpfixRecord
* Output type: none

**Example configuration:**


	<ipfixFileWriter id="11">
		<observationDomainId>99</observationDomainId>
		<maximumFilesize>64 </maximumFilesize>
		<destinationPath>/home/test</destinationPath> 
		<filenamePrefix>my_dump</filenamePrefix> 
	</ipfixFileWriter> 

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>observationDomainId </td><td> 0 </td><td> Observation Domain Id assigned to the records. </td></tr>
<tr><td> maximumFilesize </td><td>  2097152  </td><td> maximum size for the date files in KiB (maximumFilesize*1024 == maxmimum filesize in bytes) </td></tr>
<tr><td> destinationPath </td><td> ./ </td><td> Output directory for the data files. </td></tr>
<tr><td> filenamePrefix </td><td> ipfix.dump </td><td> Basename of the generated filenames. Please note that every filename will be suffixed with a consecutive 10-digit number starting at 0. </td></tr>
</table>


## IpfixNetflowExporter

Exports flows as Netflow.v5 records, filling non-existent fields with 0. Attention: do not send Biflows to this module, as Netflow.v5 only supports undirectional flows. The reverse direction will be ignored! 

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <ipfixNetflowExporter id="11">
        <host>localhost</host>
        <port>9995</port>
        <maxRecordRate>500</maxRecordRate> 
    </ipfixFileWriter> 

**Parameters:**
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td> host </td><td> none </td><td> Destination host name where Netflow packets should be sent to. </td></tr>
<tr><td> port </td><td> none  </td><td> Destination port. </td></tr>
<tr><td> maxRecordRate </td><td> 0 </td><td> Maximum number of data/flow records to be sent to the receiving side. Higher flow rates will block the exporter, so maybe a buffer is required in front of the module.  A value of 0 disables record sending limitations. The Exporter will then send records at maximum speed. </td></tr>
<tr><td> filenamePrefix </td><td> ipfix.dump </td><td> Basename of the generated filenames. Please note that every filename will be suffixed with a consecutive 10-digit number starting at 0. </td></tr>
</table> 

## IpfixReceiverFile 

Reads ipfix message from data files generated with IpfixFileWriter.

* Input type: none
* Output type: IpfixRecord

**Example configuration:**

        <ipfixReceiverFile id="1">
		<packetFileDirectory>/home/test/</packetFileDirectory>
		<packetFileBasename>my_dump</packetFileBasename>
		<ignoreTimestamps>false</ignoreTimestamps>
		<offlineSpeed>2.0</offlineSpeed>
		<from>0</from>
		<to>5</to>
		<next>5</next>
	</ipfixReceiverFile>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td> packetFileDirectory </td><td> ./  </td><td> Standard directory to read files from. </td></tr>
<tr><td> packetFileBasename </td><td> ipfix.dump </td><td> Basename of the filenames, i.e. the filename without the suffixed number. </td></tr> 
<tr><td> form </td><td> 0 </td><td> Suffix of the first file to read from. </td></tr>
<tr><td> to </td><td> end </td><td> Suffix of the last file to read from. If not specified, the suffix of the last file available will be used.</td></tr>
<tr><td> ignoreTimestamps </td><td> true </td><td> If set to false, the ipfix messages will be processed with the same delay as they were originally recorded by IpfixFileWriter</td></tr>
<tr><td> offlineSpeed </td><td> 1.0 </td><td> Sets the speed multiplier for file reading. A value %%<=%% 0 is equivalent to ignoreTimestamp=true. This value has no effect unless ignoreTimestamps is set to false. </td></tr>
</table>

## IpfixPayloadWriter

Writes IPFIX records including front payload into files. Only the first N (to be set in parameters) flows in chronological order are regarded. It is expected, that incoming flows are biflows and include front payload. For each biflow, three files are generated: .info contains header information of the flow, two .payload files contain front payload in both directions. 

* Input type: IpfixRecord
* Output type: none

**Example configuration:**
 
    <ipfixPayloadWriter id="5">
	 <destPath>payload_work</destPath>
	 <filenamePrefix>vfp</filenamePrefix>
	 <connNumber>10</connNumber>
	 <ignoreEmptyPayload>1</ignoreEmptyPayload>
    </ipfixPayloadWriter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>destPath </td><td>  none  </td><td>Relative path where output files are stored. </td></tr>
<tr><td>filenamePrefix </td><td>  none  </td><td>Prefix for generated filenames. </td></tr>
<tr><td>connNumber </td><td>  none  </td><td> Amount of connections that are recorded. If this parameter is set to 0, no sorting will be performed and all incoming flows will be directly written to filesystem. </td></tr>
<tr><td>ignoreEmptyPayload </td><td>  false  </td><td>Set to true if all connections/biflows with empty payload shoud be ignored. </td></tr>
<tr><td>ignoreIncompleteTCP </td><td>  false  </td><td> Set to true if all TCP biflows without SYN flags in both directions should be ignored. </td></tr>
<tr><td>password </td><td>  none  </td><td>Password for database access. </td></tr>
<tr><td>bufferrecords </td><td>  30  </td><td>Amount of flow records to buffer until they are written to the database.</td></tr>
<tr><td>startIndex </td><td>  0 </td><td> Start index of first flow written to disk. Useful if already partially written dump on disk needs to be completed. </td></tr>
</table>

## IpfixPrinter

Prints incoming Ipfix flows to stdout for debugging purposes.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**

    <ipfixPrinter id="8">
        <outputType>tree</outputType>
        <filename>output.log</filename>
    </ipfixPrinter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>outputType </td><td>  tree  </td><td> Determines the output format of IpfixPrinter. 'tree' constructs a tree of each incoming DataRecord with all values, 'table' constructs a table-like output format, 'line' produces one line of output per DataRecord, and 'none' does not output anything. </td></tr>
<tr><td>filename </td><td>  none  </td><td>Sets the name of the output file. If nothing is specified (which is the default), data is printed on STDOUT. </td></tr>
</table>

## IpfixQueue

Caches IPFIX records in a queue until next module is ready to process them.

* Input type: IpfixRecord
* Output type: IpfixRecord

**Example configuration:**

    <ipfixQueue id="3">
	<maxSize>10</maxSize>
	<next>6</next>
    </ipfixQueue>			

**Parameters:**
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>  maxSize </td><td>  	1  </td><td>	Maximum number of items in queue. If queue is full, no new packets are accepted and preceding modules are paused. </td></tr>
</table>

## IpfixSampler

Samples IPFIX records using a simple sampler based on modulo.

* Input type: IpfixRecord
* Output type: IpfixRecord

Example configuration:

    <ipfixSampler id="3">
	<flowRate>0.1</flowRate>
	<next>6</next>
    </ipfixSampler>			

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td> flowRate </td><td> 1 </td><td> Ratio of flows that should pass sampler. When set to 0.1, 10% of all flows pass the module. Attention: internally, after calculating the inverse, this value is converted to an integer for the modulo operation. So values close to 1 may not be reflected properly by the sampler. Values above 1 are not allowed.</td></tr>
</table>

## Observer

Captures raw packets using the PCAP interface.

* Input type: none
* Output type: Packet

**Example configuration:**
 
    <observer id="1">
	<interface>eth1</interface>
	<pcap_filter>ip</pcap_filter>
	<next>2</next>
    </observer>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>	interface </td><td> none  </td><td>Interface PCAP listens to. Do not use in combination with parameter filename. </td></tr>
<tr><td>	captureLength </td><td>  128  </td><td>Sets the capture length of each packet. Packets bigger than that size are truncated. ATTENTION: if payload is analyzed in later modules, this parameter needs to be large enough! </td></tr>
<tr><td>	filename </td><td> none  </td><td>Must be specified if Vermont needs to read from file and contains its filename. Do not use in combination with parameter interface. </td></tr>
<tr><td>	pcap_filter </td><td>  none </td><td>Filter specification which is passed to PCAP (usually `ip' to only capture IP packets). </td></tr>
<tr><td>	replaceTimestamps </td><td> false </td><td>If true, PCAP packet timestamps are replaced with current time. This parameter only applies to PCAP file reading.</td></tr>
<tr><td>	offlineSpeed </td><td>  1.0  </td><td>Only applies to PCAP file reading. Sets the speed multiplier for offline PCAP file reading. A negative value means read as fast as you can.</td></tr>
<tr><td>	offlineAutoExit </td><td>  true  </td><td>Only applies to PCAP file reading. Sets if Vermont should be shut down automatically after reading all PCAP file data. </td></tr>
<tr><td>	maxPackets</td><td> 0 </td><td> Specifies a maximum number of packets to be processed by the Observer. After this number is reached, the Observer stops reading packets and may trigger the shutdown, if parameter 'offlineAutoExit' was specified. If this parameter is set to 0, the Observer may read an infinite amount of packets. </td></tr>
</table>

## P2PDetector

Detects Peer-to-Peer Clients in a subnet. Attention: IPFIX flows must be aggregated to biflows.

* Input type: IpfixRecord
* Output type: IdmefMessage

**Example configuration:**

    <p2pDetector id="5">
	<analyzerid>P2PDetector</analyzerid>
	<interval>300</interval>
	<subnet>192.168.1.0/24</subnet>
	<udpRateThreshold>0.013</udpRateThreshold>
	<udpHostRateThreshold>0.0007</udpHostRateThreshold>
	<tcpRateThreshold>0.082</tcpRateThreshold>
	<coexistentTCPConsThreshold>2.9</coexistentTCPConsThreshold>
	<rateLongTCPConsThreshold>0.018</rateLongTCPConsThreshold>
	<tcpVarianceThreshold>0.068</tcpVarianceThreshold>
	<failedConsPercentThreshold>4.8</failedConsPercentThreshold>
	<tcpFailedRateThreshold>0.01</tcpFailedRateThreshold>
	<tcpFailedVarianceThreshold>0.3</tcpFailedVarianceThreshold>
	<next>6</next>
    </p2pDetector>	

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>analyzerid </td><td>  none </td><td>Analyzer ID which is inserted into the generated IDMEF message.</td></tr>
<tr><td>interval </td><td>  300  </td><td>Interval in seconds for repeated computing of the criteria </td></tr>
<tr><td>subnet </td><td>  0.0.0.0  </td><td>Subnet to be researched </td></tr>
<tr><td>udpRateThreshold </td><td>  0.013 </td><td>Threshold for udp rate. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>udpHostRateThreshold </td><td>  0.0007  </td><td>Threshold for udp host rate. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>tcpRateThreshold </td><td> 0.082 </td><td>Threshold for tcp rate. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>coexistentTCPConsThreshold </td><td> 2.9  </td><td>Threshold for coexistent TCP connections. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>rateLongTCPConsThreshold </td><td>  0.018  </td><td>Threshold for rate of long TCP conncetions. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>tcpVarianceThreshold </td><td> 0.068 </td><td>Threshold for variance of new TCP connections. Calculated criteria must be below this value to be detected as a peer </td></tr>
<tr><td>failedConsPercentThreshold</td><td>  4.8  </td><td>Threshold for percentage of failed TCP connections. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>tcpFailedRateThreshold </td><td>  0.01  </td><td>Threshold for rate of failed TCP connections. Calculated criteria must be above this value to be detected as a peer </td></tr>
<tr><td>tcpFailedVarianceThreshold </td><td>  0.3  </td><td>Threshold for variance of failed TCP connections. Calculated criteria must be below this value to be detected as a peer </td></tr>
</table>

## PacketFilter

Forwards packets which match specified filter configuration and drops non-matching packets.

* Input type: Packet
* Output type: Packet

**Example configuration:**

    <filter id="2">
	<countBased>
		<interval>4</interval>
		<spacing>2</spacing>
	<countBased>
	<timeBased>
		<interval>100</interval>
		<spacing>50</spacing>
	</timeBased>
	<stringBased>
		<is>bla</is>
		<isnot>blub</isnot>
		<is type="HEX">0xFF024F</is>
	</stringBased>
	<regexBased>
		<matchPattern>is\s*not</matchPattern>
	</regexBased>
	<hostBased>
		<addrFilter>src</addrFilter>
		<ip>1.2.3.4</ip>
		<ip>1.2.3.6</ip>
	</hostBased>
	<next>3</next>
    </filter>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>	countBased </td><td>  none  </td><td>Creates a count-based filter. Spacing defines the number of packets accepted at the beginning of the period, interval specifies the length of the period </td></tr>
<tr><td>	timeBased </td><td>  none  </td><td>Creates a time-based filter. Spacing defines the number of milliseconds during which time all incoming packets are accepted at the beginning of the period, interval specifies the length of the period in milliseconds.</td></tr>
<tr><td>	interval </td><td>  none  </td><td>Belongs to either countBased or timeBased filter. Specifies length of period. </td></tr>
<tr><td>	spacing </td><td>  none  </td><td>Belongs to either countBased or timeBased filter. Specifies amount of time or number of packets accepted. </td></tr>
<tr><td>	stringBased </td><td>  none  </td><td>Creates a string-based filter which scans for specified strings inside the packet payload. If more than one search element is specified, only packets will be forwarded which match **all** specifications. </td></tr>
<tr><td>	is </td><td>  none  </td><td>Accepts packets which contain included ASCII string. If attribute "type" is set to "HEX", the tag's content MUST include a hexstring which specifies the binary data to be searched for. </td></tr>
<tr><td>	isnot </td><td>  none  </td><td>Drops packets which contain included ASCII string. If attribute "type" is set to "HEX", the tag's content MUST include a hexstring which specifies the binary data to be searched for. </td></tr>
<tr><td>	regexBased </td><td>  none  </td><td>Creates a regex-based filter which scans for specified regexes inside the packet payload. If more than one regex is specified, only packets will be forwarded which match *all* specifications. </td></tr>
<tr><td>	matchPattern </td><td>  none  </td><td>Specifies a regular expression used by the regex-based filter. </td></tr>
<tr><td>	stateConnectionBased </td><td>  none  </td><td>Creates a filter which searches for TCP connections and matches all packets that contain the first N payload bytes. It uses a determinstic algorithm that will consume all the memory necessary to store all seen TCP connections. </td></tr>
<tr><td>	connectionBased</td><td>  none  </td><td>Same as stateConnectionBased filter, but uses a different algorithm for TCP connection tracking. The algorithm is probabilistic and uses a fixed amount of memory to store the TCP connections. </td></tr>
<tr><td>	timeout </td><td>  3  </td><td>Belongs to either stateConnectionBased or connectionBased filter. Specifies the time in seconds a seen TCP connection request is valid, before it will time out. </td></tr>
<tr><td>	bytes </td><td>  100  </td><td>Belongs to either stateConnectionBased or connectionBased filter. Specifies how much Payload should be exported in bytes. </td></tr>
<tr><td>	hashFunctions </td><td>  3  </td><td>Belongs to connectionBased filter. Specifies the number of hash functions that are used to index the bloom filters. </td></tr>
<tr><td>	filterSize </td><td>  1000  </td><td>Belongs to connectionBased filter. Specifies the size of the bloom filters that are used by the connection based filter. </td></tr>
<tr><td>	exportControlPackets </td><td>  true  </td><td>Controls wether TCP control packets (SYN/FIN/RST) are exported by stateConnectionBased and connectionBased filter. </td></tr>
<tr><td>	anonFilter </td><td>  none  </td><td>Specifies a filter that performs anonymization on captured network packets. Contains one or more anonFields. This tag can have several subtags. The subtags are the same ones that can be used in the RecordAnonymizer module </td></tr>
<tr><td>	payloadFilter </td><td>  none  </td><td>Payload is dropped, when this filter is specified. </td></tr>
<tr><td>	hostBased </td><td>  none  </td><td>Hostbased filter, which filters packets not belonging to any IPs listed in configuration. </td></tr>
<tr><td>	addrFilter </td><td>  none  </td><td>Specifies if source IP address ('src'), destination IP address ('dst') or both IP addresses ('both') are used in the filter. </td></tr>
<tr><td>	ip </td><td>  none  </td><td>IP address that is accepted by the filter. May appear multiple times. </td></tr>
</table>

## PacketQueue

Caches packets in a queue until next module is ready to process them.

* Input type: Packet
* Output type: Packet

**Example configuration:**

    <packetQueue id="3">
	<maxSize>10</maxSize>
	<next>6</next>
    </packetQueue>	

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>maxSize </td><td>  0  </td><td>Maximum number of items in queue. If queue is full, no new packets are accepted and preceding modules are paused.</td></tr>
</table>

## PacketAggregator

Aggregates incoming raw packets to flows according to specified parameters.

* Input type: Packet
* Output type: IpfixRecord

**Example configuration:**

    <packetAggregator id="6">
	<rule>
		<templateId>998</templateId>
		<flowKey>
			<ieName>sourceIPv4Address</ieName>
		</flowKey>
		<flowKey>
			<ieName>destinationIPv4Address</ieName>
		</flowKey>
		<flowKey>
			<ieName>protocolIdentifier</ieName>
		</flowKey>
		<flowKey>
			<ieName>sourceTransportPort</ieName>
		</flowKey>
		<flowKey>
			<ieName>destinationTransportPort</ieName>
		</flowKey>
		<nonFlowKey>
			<ieName>flowStartMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>flowEndMilliSeconds</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>octetDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>packetDeltaCount</ieName>
		</nonFlowKey>
		<nonFlowKey>
			<ieName>tcpControlBits</ieName>
		</nonFlowKey>
	</rule>
	<expiration>
		<inactiveTimeout unit="sec">1</inactiveTimeout>
		<activeTimeout unit="sec">1</activeTimeout>
	</expiration>
	<pollInterval unit="msec">1000</pollInterval>
	<next>4</next>
    </packetAggregator>	

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>templateId </td><td>  none  </td><td>Template ID (optional). </td></tr>
<tr><td>flowKey </td><td> none  </td><td>Flow key information element - flows are aggregated according to those keys. </td></tr>
<tr><td>nonFlowKey </td><td>  none  </td><td>Non-flow key information element - those IEs are aggregated. </td></tr>
<tr><td>ieName </td><td>  none  </td><td>name of the IE. </td></tr>
<tr><td>modifier </td><td>  none  </td><td>Optional field modifier for flow key IEs ("discard", "mask/X"). </td></tr>
<tr><td>match </td><td>  0  </td><td>Optional flow key filter for protocol identifier ("TCP", "UDP", "ICMP", or IANA number), IP addresses ("A.B.C.D/M"), port numbers (separated by ",", port range "A:B"), TCP control bits ("FIN", "SYN", "RST", "PSH", "ACK", "URG", separated by ","). </td></tr>
<tr><td>inactiveTimeout </td><td>  0  </td><td>Expiration timeout for idle/inactive flows. </td></tr>
<tr><td>activeTimeout </td><td>  0  </td><td>Periodic expiration timeout for long-lasting flows (typically larger than inactiveTimeout). </td></tr>
<tr><td>pollInterval </td><td>  10s  </td><td>Length of interval when flows should be exported to next module. </td></tr>
<tr><td>hashtableBits </td><td>  17  </td><td>Length of hashtable used for aggregation in bits. The resulting hashtable will have a size of 2%%^%%{hashtableBits}. </td></tr>
</table>

## PacketIdmefReporter 

For each incoming packet an IDMEF message is generated. An extract of the packet payload called snapshot may be included in the IDMEF message.

* Input type: Packet
* Output type: IdmefMessage

**Example configuration:**

    <packetIdmefReporter>
	<snapshotoffset>12</snapshotoffset>
	<snapshotlength>20</snapshotlength>
	<analyzerid>idmefreporter</analyzerid>
	<idmeftemplate>idmef/templates/idmefreporter_template.xml</idmeftemplate>
    </packetIdmefReporter>				

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>snapshotoffset </td><td>  0  </td><td>Byte offset from start of packet payload. </td></tr>
<tr><td>snapshotlength </td><td>  0  </td><td>Byte length of snapshot. If it exceeds packet length, snapshot will be truncated.</td></tr>
<tr><td>analyzerid </td><td>  none  </td><td>Analyzer ID that will be included in IDMEF message. </td></tr>
<tr><td>idmeftemplate </td><td>  none  </td><td>Path to template file for IDMEF message. </td></tr>
</table>

## PcapExporterFile

Exports incoming packets into a file in PCAP format.

* Input type: Packet
* Output type: none

**Example configuration:**

    <pcapExporterFile>
	<filename>output.pcap</filename>
    </pcapExporterFile>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>filename </td><td>  none  </td><td>Name of the output pcap file. </td></tr>
<tr><td>linkType </td><td>  EN10MB  </td><td>Data link type of the output file. Names are DLT_ names form the pcap man page with the DLT_ removed (see `man pcap') </td></tr>
<tr><td>snaplen </td><td>  PCAP_MAX_CAPTURE_LENGTH  </td><td>Snaplen for the pcap file </td></tr>
</table>

## PcapExporterPipe

Writes packets in PCAP format into a pipe, allowing another process to read these packets via STDIN.

* Input type: Packet
* Output type: none

**Example configuration:**

    <pcapExporterPipe>
	<logfilebasename>/tmp/pcap_exporter_fifo</logfilebasename>
	<snaplen>1512</snaplen>
	<sigkilltimeout>4</sigkilltimeout>
	<command>tcpdump -nr -</command>
	<workingpath>/tmp</workingpath>
    </pcapExporterPipe>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>logfilebasename </td><td>  none  </td><td>If specified, STDOUT and STDERR of fiforeadercmd will be redircted into this file. </td></tr>
<tr><td>command</td><td>  none  </td><td>A single (i.e. no shell) command, which must read PCAP files via STDIN. </td></tr>
<tr><td>workingpath</td><td> none </td><td>Working directory for the command to be executed. </td></tr>
<tr><td>sigkilltimeout</td><td>  1 </td><td>Maximum additional waiting time in seconds, until a SIGKILL is sent to the reader process on module shutdown.</td></tr>
<tr><td>appenddate </td><td>  false </td><td>If set to true, the logfilename given as logfilebasename will be suffixed with the current time and date</td></tr>
<tr><td>restartonsignal </td><td>  false </td><td>If set to true, the command specified as fiforedercmd will be restarted, when a SIGUSR2 is sent to vermont </td></tr>
<tr><td>linkType </td><td> EN10MB  </td><td>Data link type of the output file. Names are DLT_ names form the pcap man page with the DLT_ removed (see `man pcap') </td></tr>
<tr><td>snaplen </td><td>  PCAP_MAX_CAPTURE_LEN </td><td>Snaplen for the pcap file </td></tr>
<tr><td>restartInterval </td><td>  0  </td><td> If > 0, the process is restarted regularly every restartIntervall seconds, whereby the incoming packets' capture timestamp is used.  </td></tr>
</table>

## PsampExporter

Exports incoming packets as PSAMP records over the network.

* Input type: Packet
* Output type: none

**Example configuration:**

    <psampExporter id="1">
	<observationDomainId>123</observationDomainId>
	<ipfixPacketRestrictions>
		<maxPacketSize>200</maxPacketSize>
		<maxExportDelay unit="msec">500</maxExportDelay>
	</ipfixPacketRestrictions>
	<packetReporting>
		<templateId>888</templateId>
		<reportedIE>
			<ieName>sourceIPv4Address</ieName>
		</reportedIE>
		<reportedIE>
			<ieName>destinationIPv4Address</ieName>
		</reportedIE>
		<reportedIE>
			<ieName>ipPayloadPacketSection</ieName>
			<ieLength>65535</ieLength>
		</reportedIE>
	</packetReporting>
	<collector>
		<ipAddress>127.0.0.1</ipAddress>
		<transportProtocol>UDP</transportProtocol>
		<port>4739</port>
	</collector>
    </psampExporter>			

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>observationDomainId </td><td>  0 </td><td>Observation Domain ID of the exporter. </td></tr>
<tr><td>ipfixPacketRestrictions </td><td>  none  </td><td>Restrictions for IPFIX packets. </td></tr>
<tr><td>maxPacketSize </td><td>  none  </td><td>Maximum size of IPFIX packets. </td></tr>
<tr><td>maxExportDelay </td><td>  none </td><td>Maximum delay until IPFIX packet is sent to destination. </td></tr>
<tr><td>packetReporting </td><td>  none  </td><td>Specifies elements to be exported for one template. </td></tr>
<tr><td>templateId </td><td>  0  </td><td>Specifies template ID. </td></tr>
<tr><td>reportedIE </td><td>  none  </td><td>Specifies one information element to be reported. </td></tr>
<tr><td>ieName </td><td>  none  </td><td> IPFIX type id of element to be exported. </td></tr>
<tr><td>ieLength </td><td>  none  </td><td>Optional specification of element length (usually only used by "ipPayloadPacketSection". </td></tr>
<tr><td>collector </td><td>  none  </td><td>Contains specification of one destination for PSAMP records. </td></tr>
<tr><td>idAddress </td><td>  none  </td><td>IP address of destination. </td></tr>
<tr><td>transportProtocol </td><td>  none  </td><td>Transport protocol to be used. Currently only "UDP" is supported. </td></tr>
<tr><td>port </td><td> 4739  </td><td> Port of destination. </td></tr>
<tr><td>templateRefreshRate </td><td>  5000  </td><td>Number of records, until template is resent. </td></tr>
<tr><td>templateRefreshInterval </td><td> 30s  </td><td>Time, until template is resent. </td></tr>
</table>

## RecordAnonymizer

This module is capable of anonymizing arbitary fields within IPFIX-Records using different anonymization methods.

* Input type: IpfixRecord
* Output type: IpfixRecord

**Example configuration:**

    <anonRecord id="3">
	<anonField>
		<anonIE>
			<ieName>sourceIPv4Address</ieName>
		</anonIE>
		<anonMethod>CryptoPan</anonMethod>
		<anonParam>insert key here</anonParam>
	</anonField>
	<anonField>
		<anonIE>
			<ieName>destinationIPv4Address</ieName>
			<ieLength>4</ieLength>
		</anonIE>
	<anonMethod>CryptoPan</anonMethod>
		<anonParam>insert key here</anonParam>
	</anonField>
	<copyMode>false</copyMode>
	<next>6</next>
    </anonRecord>

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>anonField</td><td>  none  </td><td>Specifies one field and an anonymization method for that field. Contains one anonIE, one anonMethod and an optional anonParam tag. </td></tr>
<tr><td>anonIE </td><td>  none  </td><td>Specifies the information element that needs to be anonymized. Belongs to anonField.</td></tr>
<tr><td>ieName </td><td>  none  </td><td>Specifies the name of the field that needs to be anonymized. Belongs to anonIE.</td></tr>
<tr><td>anonMethod</td><td>  none  </td><td>Specifies the anonymization method that is used to anonymize a given header field. Belongs to anonField. Possible values are: BytewiseHashHmacSha1, BytewiseHashSha1, ConstOverwrite, ContinuousChar, HashHmacSha1, HashSha1, Randomize, Shuffle, Whitenoise, CryptoPan </td></tr>
<tr><td>anonParam </td><td>  none  </td><td>Specifies an optional parameter to the anonymization method. Different methods need different params. ByteWiseHashHmacSha1, HashHmacSha1 need an variable sized key. ConstOverwrite needs one character as parameter. CryptoPan needs an 32 bytes long parameter (16 bytes key, 16 bytes pad). For CryptoPan and ConstOverwrite, keys can be specified as normal text, or as hexadecimal string starting with '0x'. </td></tr>
<tr><td>copyMode </td><td>  false  </td><td>If true, the Record Anonymizer creates a copy of the incoming record and leaves the original record unchanged. Copy mode should be turned on if the original records are processed by other moduls as well.</td></tr>
</table>

## SensorManager 

Module which controls all sensors ("Messfühle") inside Vermont. It does not have any in- or output types and must not be connected to any other module. It is recommended to set its ID to 99 to express its special role. If this module is specified in the configuration, available sensors are activated and polled regularly. It may only be specified once.

* Input type: none
* Output type: none

**Example configuration:**

    <sensorManager id="99">
	<checkinterval>2</checkinterval>
	<outputfile>sensor_output.xml</outputfile>
    </sensorManager>	

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>checkinterval </td><td>  2  </td><td>Interval in seconds, when all sensors are polled and the output file is written to. </td></tr>
<tr><td>outputfile </td><td>  ''sensor_output.xml''  </td><td>Path to file, where sensor data is stored. </td></tr>
<tr><td>append </td><td>  0  </td><td>Set to 1 if output file should be appended to, and not overwritten. </td></tr>
</table>

## TrwPortscanDetector

Detects horizontal portscans in incoming IPFIX flows. Attention: IPFIX flows must be aggregated to biflows. To achieve best results, flows should contain the following IEs:

    sourceIPv4Address
    destinationIPv4Address
    sourceTransportPort
    destinationTransportPort
    protocolIdentifier
    flowStartMilliSeconds
    flowEndMilliSeconds
    revFlowStartMilliSeconds
    revFlowEndMilliSeconds
    octetDeltaCount
    revOctetDeltaCount
    packetDeltaCount
    revPacketDeltaCount
    tcpControlBits
    revTcpControlBits

* Input type: IpfixRecord
* Output type: IdmefMessage

**Example configuration:**

    <trwPortscanDetector id="8">
	<analyzerid>trwportscandetector</analyzerid>
	<idmeftemplate>idmef/templates/trwportscan_template.xml</idmeftemplate>
	<hashbits>20</hashbits>
	<timeexpirepending>86400</timeexpirepending>
	<timeexpirescanner>1800</timeexpirescanner>
	<timeexpirebenign>1800</timeexpirebenign>
	<timecleanupinterval>10</timecleanupinterval>
	<next>9</next>
    </trwPortscanDetector>	

**Parameters:**
<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>analyzerid </td><td>  none  </td><td>Analyzer ID which is inserted into the generated IDMEF message. </td></tr>
<tr><td>idmeftemplate </td><td>  none  </td><td>Path to IDMEF template which is used to generate the IDMEF message. </td></tr>
<tr><td>hashbits </td><td>  20  </td><td>Amount of bits used for hashtable to contain watched IP addresses. </td></tr>
<tr><td>timeexpirepending </td><td>  86400  </td><td>Seconds, until non-classified inactive IP addresses are purged from table. </td></tr>
<tr><td>timeexpirescanner </td><td> 1800  </td><td>Seconds, until as portscanner classified IP addresses are purged from table. </td></tr>
<tr><td>timeexpirebenign </td><td>  1800  </td><td>Seconds, until as benign classified IP addresses are purged from table.</td></tr>
<tr><td>timecleanupinterval </td><td>  10  </td><td>Interval length in seconds, when IP address table is scanned for entries to be purged.</td></tr>
</table>

## FlowLenAnalyzer

Output statistics on the observed flow lenghts. Usefull for getting data for flow len distributions from the network.

* Input type: IpfixRecord
* Output type: none

**Example configuration:**
  
    <flowLenAnalyzer id="10">
         <flowFilename>biflowlens.txt</flowFilename>
         <binFilename>bins.txt</binFilename>
         <bins>100,1000,10000,100000,1000000,10000000,100000000,1000000000,10000000000</bins>
    </flowLenAnalyzer> 

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>flowFileName</td><td> none </td><td>Output file for flowlen information.</td></tr>
<tr><td>binFileName</td><td> none </td><td>Output file for binned flow len information</td></tr>
<tr><td>bins</td><td> none </td><td>Comma separated list of bins that are used to group flow lens</td></tr>
</table>

## NetflowV9Converter

Converts NetflowV9Records into IpfixRecords. The main difference between both type of records are their notion of times. IPFIX uses timestamps that are based on the current time encoded in unix timestamps (relative to 1/1/1970) while NetflowV9 uses timestamps that are relative to the uptime of the flow monitor. 
The module converts the NetflowV9 timestamps into IPFIX timestamps and generates IPFIX compliant records. 

* Input type: NetFlowRecords
* Output type: IpfixRecords

**Example configuration:**
       
    <netflowV9Converter id="2">
        <keepFlowSysUpTime>true</keepFlowSysUpTime>
        <next>3</next>
    </netflowV9Converter> 

**Parameters:**

<table>
<tr><td><b>Element name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td>copyMode</td><td>true</td><td>Defines whether a record is modified in-place or if a modified copy is created and passed to the other modules.</td></tr>
<tr><td>keepFlowSysUpTime</td><td>false</td><td>Defines if old NetFlowV9 timestamps are replaced by the new timestamps or if the new timestamps are added to the flow record. If this configuration is true, the old timestamps will be preserved. If set to false, then the old timestamps will be replaced.</td></tr>
</table>


