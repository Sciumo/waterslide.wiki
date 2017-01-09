WaterSlide is an event-at-a-time architecture for processing metadata. It is
designed to take in a set of streaming events from multiple sources,
process them through a set of modules ("kids"), and return meaningful outputs.
The user specifies a directed processing graph ("pipeline") of kids used to
process data, both raw content (e.g., files, binary structures) and metadata 
about content. Kids can be filters, aggregators, annotators, decoders,
translators, and collectors. Code is only executed when data is made available
to a processing operation.

WaterSlide can be used as a streaming MapReduce framework for complex event
processing. It is designed to efficiently process data by minimizing copies,
grouping data, and reusing memory. It contains specially designed data
structures intended to explore event correlation on a massive scale with data
that is fragmented across process and systems. As with most stream processing
frameworks, many WaterSlide processing functions favor efficient approximate
computation over less-efficient exact computations.

WaterSlide can be used for a variety of purposes. It is used to generate
interesting metadata from live data streams.

Key Features:

1. processing graph built at execution via command line or config file
1. processing graph can have feedback loops
1. zero-copy data processing, multiple "in flight" references to data
1. generic processing functions that can work on any datatype
1. anything that can be hashed can be used as a key for tracking state
1. simple plug-in style development model
1. built to handle text and binary metadata types
1. expiring data structures for state tracking
1. capable of reading from multiple sources
1. Graphviz visualization of processing graph
1. dynamic by-label sub-selection of data
1. data garbage collection/reuse
