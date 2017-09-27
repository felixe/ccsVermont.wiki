# Configuration

Quick link to [[Module Configuration Description|ModuleConfiguration]].

Vermont is heavily modularized. Different functions are realized in separate modules which usually have one input stream and one output stream. A stream either consists of packets, records, or IDMEF messages:

* Packet stream:    
Carries raw packet captured from a network interface or read from a PCAP file. The corresponding ''class Packet'' provides pointers to available headers, such as IP header and transport header, and the included payload. Since the snap length is usually restricted, longer packets are not available in full length. If packets are captured at an interface, the snap length can be configured in configuration of module Observer. Note that maximum configurable snap length is limited by a constant which can be adapted at compile time if necessary.

* Record stream:    
Carries data records and template records. Each record corresponds to an object of the ''class IpfixRecord''. Every data record contains a pointer to the corresponding template which enables its decoding. 

* IDMEF message stream:    
Carries IDMEF messages in XML format. IDMEF messages are created by analyzer modules and contain information about a detected event.

Modules can be concatenated by linking the the output stream of one module to the input stream of another. Two modules may only be connected if the output stream type matches the input stream type. 

A module may pass its output to multiple modules. In this case, only pointers to the outgoing stream objects are copied but not the objects themselves. Hence, if one module modifies certain parts of the objects, the input of modules which are located in a parallel concatenation may be influenced as well. This aspect must be regarded when setting up the configuration and module structure. 

Modules are not able to process multiple input streams. For this purpose, queues can be prepended to a module in order to perform synchronization tasks between multiple input streams. If no such queue is specified in front of a module that is configured to process multiple input streams, a queue of length of 1 is automatically inserted.

To specify the concatenation between modules, each module is identified by a unique ID number. \<next\> tags in the module configuration specify the modules which receive and process the output stream.

Roughly, Vermont’s modules can be classified into the following groups:

* Modules which have no input stream:

<table>
<tr>
<td>Modules</td>
<td>External Input</td>
<td>Output Stream</td>
</tr>
<tr>
<td>[[IpfixCollector|ModuleConfiguration#ipfixCollector]]</td>
<td>IPFIX/UDP, IPFIX/SCTP</td>
<td>records</td>
</tr>
<tr>
<td>[[IpfixDbReader|ModuleConfiguration#ipfixdbreader]]</td>
<td>MySQL, PostgreSQL, Oracle DB</td>
<td>records</td>
</tr>
<tr>
<td>[[IpfixReceiverFile|ModuleConfiguration#ipfixReceiverFile]]</td>
<td>file</td>
<td>records</td>
</tr>
<tr>
<td>[[Observer|ModuleConfiguration#observer]]</td>
<td>interface, PCAP file</td>
<td>records</td>
</tr>
</table>

* Modules which have input and output stream:

<table>
<tr>
<td>Modules</td>
<td>Input Stream</td>
<td>Output Stream</td>
</tr>
<tr>
<td>[[IpfixAggregator|ModuleConfiguration#ipfixaggregator]]</td>
<td>records</td>
<td>records</td>
</tr>
<tr>
<td>[[IpfixQueue|ModuleConfiguration#ipfixqueue]]</td>
<td>records</td>
<td>records</td>
</tr>
<tr>
<td>[[IpfixSampler|ModuleConfiguration#ipfixsampler]]</td>
<td>records</td>
<td>records</td>
</tr>
<tr>
<td>[[PacketAggregator|ModuleConfiguration#packetaggregator]]</td>
<td>packets</td>
<td>records</td>
</tr>
<tr>
<td>[[PacketFilter|ModuleConfiguration#packetfilter]]</td>
<td>packets</td>
<td>packets</td>
</tr>
<tr>
<td>[[PacketIdmefReporter|ModuleConfiguration#packetidemfreporter]]</td>
<td>packets</td>
<td>IDMEF messages</td>
</tr>
<tr>
<td>[[PacketQueue|ModuleConfiguration#packetqueue]]</td>
<td>packets</td>
<td>packets</td>
</tr>
<tr>
<td>[[P2PDetector|ModuleConfiguration#p2pdetector]]</td>
<td>records</td>
<td>IDMEF messages</td>
</tr>
<tr>
<td>[[RecordAnonymizer|ModuleConfiguration#recordanonymizer]]</td>
<td>records</td>
<td>records</td>
</tr>
<tr>
<td>[[TrwPortscanDetector|ModuleConfiguration#trwportscandetector]]</td>
<td>records</td>
<td>IDMEF messages</td>
</tr>
<tr>
<td>[[AutoFocus|ModuleConfiguration#autofocus]]</td>
<td>records</td>
<td>IDMEF messages</td>
</tr>
<tr>
<td>[[IpfixIDS|ModuleConfiguration#ipfixIDS]]</td>
<td>records</td>
<td>records</td>
</tr>

</table>

* Modules with no output stream:

<table>
<tr>
<td>Modules</td>
<td>Input Stream</td>
<td>External Output</td>
</tr>
<tr>
<td>[[FrontPayloadSigMatcher|ModuleConfiguration#frontpayloadsigmatcher]]</td>
<td>records</td>
<td>standard out</td>
</tr>
<tr>
<td>[[HostStatistics|ModuleConfiguration#hoststatistics]]</td>
<td>records</td>
<td>log file</td>
</tr>
<tr>
<td>[[IpfixExporter|ModuleConfiguration#ipfixexporter]]</td>
<td>records</td>
<td>IPFIX/UDP, IPFIX/SCTP</td>
</tr>
<tr>
<td>[[IpfixFileWriter|ModuleConfiguration#ipfixfilewriter]]</td>
<td>records</td>
<td>file</td>
</tr>
<tr>
<td>[[IpfixDbWriter|ModuleConfiguration#ipfixdbwriter]]</td>
<td>records</td>
<td>MySQL, PostgreSQL, Oracle DB</td>
</tr>
<td>[[IpfixPayloadWriter|ModuleConfiguration#ipfixpayloadwriter]]</td>
<td>records</td>
<td>files</td>
</tr>
<tr>
<td>[[IpfixPrinter|ModuleConfiguration#ipfixprinter]]</td>
<td>records</td>
<td>standard out</td>
</tr>
<tr>
<td>[[IdmefExporter|ModuleConfiguration#idmefexporter]]</td>
<td>IDMEF messages</td>
<td>files/socket</td>
</tr>
<tr>
<td>[[PcapExporter|ModuleConfiguration#pcapexporter]]</td>
<td>packets</td>
<td>PCAP file</td>
</tr>
<tr>
<td>[[PsampExporter|ModuleConfiguration#psampexporter]]</td>
<td>packets</td>
<td>IPFIX/UDP, IPFIX/SCTP</td>
</tr>
<tr>
<td>[[IpfixIDS|ModuleConfiguration#ipfixIDS]]</td>
<td>records</td>
<td>alert file</td>
</tr>

</table>

The module configuration parameters are explained in detail [[here|ModuleConfiguration]].
