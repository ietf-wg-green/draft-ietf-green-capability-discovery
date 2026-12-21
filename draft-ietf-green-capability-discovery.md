---
title: "A YANG Data Model for Power State Capability Discovery"
abbrev: "Power State Capability Discovery"
docname: draft-ietf-green-capability-discovery-latest
category: std
submissiontype: IETF
consensus: true
stand_alone: yes

ipr: trust200902
area: Operations and Management
workgroup: GREEN Working Group
keyword:
  - energy efficiency
  - power state
  - capability discovery
  - YANG

coding: utf-8
pi: [toc, sortrefs, symrefs]

venue:
  group: "Getting Ready for Energy-Efficient Networking"
  type: ""
  mail: "green@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/green/"
  github: "ietf-wg-green/draft-ietf-green-capability-discovery"
  latest: "https://ietf-wg-green.github.io/draft-ietf-green-capability-discovery/draft-ietf-green-capability-discovery.html"

author:

 - ins: B. Claise
   fullname: Benoit Claise
   organization: Everything OPS & Arrcus
   country: Belgium
   email: benoit@everything-ops.net
 - ins: N. Warnke
   fullname: Nils Warnke
   organization: Deutsche Telekom
   country: Germany
   email: Nils.Warnke@telekom.de
 - ins: R. Rahman
   fullname: Reshad Rahman
   organization: Equinix
   country: Canada
   email: reshad@yahoo.com
 - ins: G. Chen
   fullname: Gen Chen
   organization: Huawei
   country: China
   email: chengen@huawei.com
 - ins: G. Woodward
   fullname: Gary Woodward
   organization: Virgin Media O2
   country: UK
   email: gary.woodward1@virginmediao2.co.uk

normative:
  RFC2119:
  RFC8174:
  RFC9196:
  RFC8348:
  RFC8341:
  RFC7950:
  RFC3688:
  RFC6020:
  I-D.ietf-green-power-and-energy-yang:
  I-D.ietf-green-terminology:
  I-D.ietf-netmod-yang-semver:

informative:
  RFC9195:
  RFC9907:
  RFC8340:
  RFC6241:
  RFC4252:
  RFC8040:
  RFC8342:
  RFC9846:
  RFC9000:
  RFC7951:
  RFC8792:
  RFC7942:
  RFC8641:
  I-D.ietf-green-framework:
  I-D.ietf-green-use-cases:
  I-D.opsawg-poweff:
  I-D.ietf-netconf-yp-transport-capabilities:
  I-D.many-teas-power-steering:
  I-D.many-lsr-power-group:

--- abstract

This document defines a YANG data model that augments the system
capabilities model of RFC 9196 to allow a network element to advertise,
per hardware Component, the set of Power States that the Component
supports, together with a static characterization of each such state:
the expected and maximum Power the Component draws in it, and the time
to enter and exit it, as well as the range of Power Cap limits the
Component accepts.

This capability model complements the operational Power and Energy data
model defined in the Power and Energy YANG module, which reports the
current Power State and the measured Power of a Component, but not which
Power States are available, how much Power each draws, or how long
transitions between them take. It is anchored to the hardware inventory
of RFC 8348 and, because it is static, may be provided at implementation
time as YANG instance data per RFC 9195 so that an Energy Management
System can learn a platform's Power State capabilities before the
equipment is deployed or even powered on.

--- middle

# Introduction {#intro}

Networks are provisioned for peak demand and might be over-provisioned
some of the time. Reducing the Energy consumed by the idle capacity
requires the ability to place selected Components into a low-power
(sleep) Power State when they are not needed, and to return them to full
operation when demand returns. On high-speed platforms the pluggable
optics can draw more Power than the forwarding ASIC, so interfaces and
their transceivers are a primary target for such Power States. To
determine which Components can be placed in a low-power state, and to
estimate the resulting Energy Saving, the Energy Management System, the
controller, or the distributed path computation (depending on
operational design) draws on three things about each Component:

1.  which Power States the Component actually supports;

2.  where it is known, how much Power the Component draws in each
   supported state; and

3.  where it is known, how long the Component takes to enter and exit
   each Power State.

The Power and Energy YANG module
{{I-D.ietf-green-power-and-energy-yang}}, developed in the IETF GREEN
(Getting Ready for Energy-Efficient Networking) Working Group, models
the operational side of this problem: for each Energy Object, an
operator configures the desired Power State in the admin leaf, and the
Device reports the Power State it is actually in (the oper leaf) and the
measured Power, received and provided. It does not, however, describe
which Power States a Component is capable of entering. It reports a
single Nameplate Power for the Component, but not the Power the
Component draws in each supported Power State, which is precisely what a
Power Savings Potential calculation needs. That information is a
capability: it is essentially static, it is a property of the platform
rather than of the running datastore, and it is useful before the Device
is even powered on.

No common capability model exists today, so each Consumer defines the
pieces it needs. The Power Conserving Path Placement Strategy
{{I-D.many-teas-power-steering}} and its IS-IS encoding
{{I-D.many-lsr-power-group}} introduce their own "sleep-capable"
indication and Power Savings Potential value, defined independently of
the Power and Energy YANG module. This document defines a single
capability model, discoverable through the standard system capabilities
mechanism of {{RFC9196}}, from which those quantities can be derived
(for example, Power Savings Potential as the difference between the
nominal Power of `power-state-on` and that of a low-power state), rather
than defined separately by each Consumer.

This capability model reports steady-state, per-Power-State Power. Peak
or inrush (transient) Power is out of scope, and so are power supply
capabilities; a power supply's own Power, its consumption and rated
output, is reported by the Power and Energy YANG module
{{I-D.ietf-green-power-and-energy-yang}}. Coordinating energy-saving
actions across layers, for example when an IP-layer Power State change
affects an optical channel or wavelength, is also out of scope. This
model supplies the capability input to the systems that perform that
coordination.

## Requirements Language {#req-lang}

{::boilerplate bcp14-tagged}

## Terminology {#terminology}

This document makes use of the terms defined in
{{I-D.ietf-green-terminology}}. Terms reused from that document are
capitalized in this specification, including in particular Component,
Device, Energy, Power, Power State, Power State Set, Nameplate Power,
Energy Object, Energy Saving, and Energy Management System. The term
Consumer, defined below, is capitalized for the same reason, to
distinguish it from a consumer of Energy.

The term "Power Savings Potential (PSP)" is used as defined in
{{I-D.many-teas-power-steering}}.

The term Power Cap is used as defined in
{{I-D.ietf-green-power-and-energy-yang}}, and is capitalized as there.

In this document, 'admin' and 'oper' are the two Power State leaves of
the Power and Energy YANG module
{{I-D.ietf-green-power-and-energy-yang}}: 'admin' is the
administratively requested Power State of a Component, configured in the
energy-control tree, and 'oper' is its operational Power State, reported
in the energy-objects tree. Each carries a power-state identity value;
power-state-on, power-state-off, and power-state-sleep are those
identity values, and the supported-power-state list defined here
enumerates which of them a Component supports.

This document uses the following terms:

capability:
:  information about what a Device or its Components support, advertised
  with the mechanism of {{RFC9196}}, whether provided at implementation
  time or reported at runtime. A capability is not an entitlement or
  license grant.

Consumer:
:  any system that reads the Power State capabilities, whether from a
  Device or from an instance data file, for example an Energy Management
  System, a controller, a path computation function, or a planning tool.

`max-power` (per Power State):
:  the maximum sustained (continuous) Power a Component may draw in a
  given Power State, the per-state counterpart of Nameplate Power. It is
  a rated design ceiling, not an expected operating value, and not a
  transient or inrush peak. For `power-state-on` (the most
  power-consuming state) it is at most the Component's Nameplate Power
  (see {{relationship}}).

`nominal-power` (per Power State):
:  the Power a Component is expected to draw in a given Power State
  under normal operation. The actual Power drawn depends on the offered
  load, the operating temperature, and other environmental conditions,
  and is therefore network-specific; `nominal-power` is a typical value,
  itself typically lower than `max-power`. Here "nominal" denotes the
  expected operating value, not the manufacturer's rating.

# Applicability {#applicability}

The capability model defined in this document is a prerequisite for any
function that reasons about what a Component can do with its Power.

Inventory and audit:
:  An operator can determine which deployed Components (which
  interfaces, which line cards, which chassis) are sleep-capable and
  which are not. Without such an inventory, the question of which parts
  of a network can be turned off cannot be answered systematically.

Energy Efficiency control:
:  An Energy Management System that intends to place a line card in a
  low-power Power State, by writing the `admin` leaf in
  {{I-D.ietf-green-power-and-energy-yang}}, needs to know which Power
  States that line card supports before making the request.

Energy modelling:
:  An Energy Management System can estimate off-line the Energy Saving
  of a proposed policy, such as putting a set of interfaces to sleep
  overnight, without changing the state of the running network.

Traffic engineering:
:  A path computation that concentrates traffic in order to idle links
  and the line cards behind them, such as
  {{I-D.many-teas-power-steering}}, needs the same information as a
  static input. This is one Consumer among several, not the only one.

Cross-checking the control plane:
:  A controller can validate the Power Savings Potential advertised by
  the IGP against the rated Power reported here, detecting
  misconfiguration or stale advertisements.

Platform comparison:
:  Two router models can be compared on the Power States they support,
  and the Power each state draws, in a single vendor-independent
  encoding.

Capacity and power budget planning:
:  Because the capability may be published as YANG instance data
  {{RFC9195}}, the expected and maximum Power of a chassis populated
  with a given set of line cards can be computed before the equipment is
  ordered or installed.

## Applicability to the GREEN Use Cases {#applicability-use-cases}

This section analyzes the applicability of this document against the use
cases specified in {{I-D.ietf-green-use-cases}}.

Note: {{I-D.ietf-green-use-cases}} is a work in progress. If it does not
progress to publication, this section might be removed.

The following use cases depend on the Power State capabilities defined
in this document:

*  "Selective reduction of energy consumption in network parts
  proportional to traffic levels": before a Component can be placed in a
  low-power Power State as traffic falls, a management system must know
  that the Component supports such a state, and how much Power that
  would save.

*  "WLAN Network Energy Saving": this use case distinguishes several
  low-power modes and calls for coordinated management of them: when
  some access points enter lower Power States, neighboring access points
  adjust their transmit power to compensate for coverage. This model
  provides the per-state Power information on which such coordination
  depends.

*  "Fixed Network Energy Saving": deactivating Components during
  low-traffic periods requires knowing which Components can be
  deactivated.

*  "Energy Efficiency Network Management": the set of supported Power
  States and the rated Power of each completes the visibility that the
  operational model provides for the current state.

*  "Energy Efficiency Under Power Shortage": planning which Components
  to place in a low-power Power State under a constrained power budget
  requires the Power of each state in advance.

*  "Incremental Application of the GREEN Framework": an operator
  applying the framework to an installed base can discover which
  deployed Components are capable of Energy Saving and which are not.

*  "Dynamic adjustment of network element throughput according to
  traffic levels in wireless transport networks": the adjustment
  requires the set of states the network element supports.

*  "Network-level Cross Layer Energy Saving" and "AI Agents for Energy
  Efficiency Management": coordinated or agent-driven optimization
  needs, as input, a machine-readable, vendor-independent description of
  what each Component can do.

# Design Overview {#design}

The design follows five principles. The final subsection records a
limitation of the current approach regarding the potential repetitive
information.

## Capability is Kept Separate from Operational State {#d-separation}

The set of supported Power States and their characterization is a
capability, not operational state. It is therefore carried in the system
capabilities subtree of {{RFC9196}} rather than being mixed into the
operational `power` data of {{I-D.ietf-green-power-and-energy-yang}}.
Keeping the capability model separate from live status lets a management
system learn a Component's Power States without querying an operational
Device and, as {{d-instance-data}} describes, even from a
vendor-supplied file before the Component is deployed.

## Capability is Anchored to the Hardware Component {#d-anchor}

A Power State is a property of a physical Component (a line card, a
fabric, an optical module), which is exactly the entity that is placed
into a low-power state. This document therefore anchors the capability
to a Component in the hardware inventory {{RFC8348}}, using the per-node
capability mechanism of {{RFC9196}}. Here "node" is a schema (data)
node, not a Device: each `per-node-capabilities` entry is bound to a
single physical Component by setting its `node-selector` to that
Component's `/hardware/component` entry.

The `node-selector` is of type node-instance-identifier, defined in
{{RFC8341}} and reused by {{RFC9196}}: an instance-identifier in which
the predicates for keys are optional. Although that type originates in
the NACM module, it carries no access-control semantics and can address
any data node. Because `/hardware/component` is operational state, the
capability is advertised under the operational datastore {{RFC8342}}, as
illustrated below:

~~~~
system-capabilities
  datastore-capabilities [datastore = ietf-datastores:operational]
      // hardware components live in the operational datastore
    per-node-capabilities [node-selector =
        "/ietf-hardware:hardware/component[name='linecard-3']"]
      // node-selector: an RFC 8341 node-instance-identifier,
      // resolving here to an RFC 8348 hardware component
      power-state-capabilities { ... }   // added by this document
~~~~

No new correlation identifier is required. The Power and Energy YANG
module already binds each of its `energy-object` instances to a hardware
Component through the `source-component-id` leafref to
`/hw:hardware/hw:component/hw:name`. As a result the hardware inventory
(RFC 8348), the capability model (this document), and the live
operational state ({{I-D.ietf-green-power-and-energy-yang}}) all refer
to one and the same Component name, and no change to the Power and
Energy YANG module is needed.

The `nominal-power` and `max-power` reported for a Component are the
Power of that Component alone; they do not include the Power of its
child Components in the {{RFC8348}} hardware hierarchy. Each Component
(chassis, line card, port, transceiver, ...) advertises its own values,
so the Power of a larger assembly, for example a chassis populated with
line cards and their transceivers, is obtained by summing the
per-Component values over the relevant subtree, each Component counted
once, with no double counting.

{{I-D.ietf-green-power-and-energy-yang}} uses the opposite convention
for the Power and Energy that it reports: the values of an Energy Object
include those of the Energy Objects that it contains, following the same
{{RFC8348}} containment tree, and only Energy Objects that are not
contained in one another are summed. That convention suits measurements,
which are taken at runtime on the Components actually installed.
However, that convention does not suit capabilities. On a modular
Device, the Components that a chassis or a line card contains might
change over time ({{d-instance-data}}), so a value that included them
would change whenever a line card or a transceiver is inserted or
removed: it would no longer be a static property of the Component, could
not be published in advance as instance data, and would have to be
published for every combination of contained Components. A Power State
also applies to a Component on its own, while the Components that it
contains can be in other Power States. Per-Component capability values
avoid both problems, and the value of any assembly can be derived from
them; the reverse is not possible. For a Component that contains no
other Component, the two conventions give the same value. {{op}}
describes how the advertised values are compared with those reported by
{{I-D.ietf-green-power-and-energy-yang}}.

A per-Component capability entry likewise applies only to the Component
that its node-selector names. It says nothing about that Component's
child Components, so a Consumer cannot infer that subordinate Components
support a Power State because their parent does. A capability that
applies to only some Components, for example some of the ports of a line
card, is advertised on those Components and not on the parent.

## Power State Names are Reused, Not Reinvented {#d-identities}

The supported Power States are identified by identities derived from the
`power-state` base identity already defined in
{{I-D.ietf-green-power-and-energy-yang}} (namely `power-state-on`,
`power-state-off`, and `power-state-sleep`). Where a Component supports
more than one low-power depth, additional identities are derived from
`power-state-sleep`; such a collection of related states forms a Power
State Set, as described in {{I-D.ietf-green-framework}}; its member
names should follow the power-state identity hierarchy of
{{I-D.ietf-green-power-and-energy-yang}}, which maintains alignment with
the IANA Power State Set Registry, rather than being independently
invented, so that Consumers can compare states across vendors. A
Component advertises the Power States that it actually supports; for
example, a Component that cannot be turned off independently of its
parent Component does not list power-state-off. Each Power State that a
Component supports, power-state-off included, is advertised as its own
entry; the examples in {{example}} list only the states that each
example needs.

## The Characterization is a Reusable Grouping {#d-grouping}

The per-state characterization is defined once, as the YANG grouping
`power-state-capability` ({{module}}). The grouping is used both at the
system-wide level and at the per-Component level of {{RFC9196}}, the
same two-level structure as the companion
`ietf-notification-capabilities` module of {{RFC9196}}.
{{I-D.ietf-netconf-yp-transport-capabilities}} uses the same mechanism
for YANG-Push transport capabilities, although it augments at the
system-wide level only.

## Capability MAY be Provided as Instance Data (RFC 9195) {#d-instance-data}

Because the capability of a given Component is static and
platform-specific, it can be, but does not have to be, read from an
operational Device. It MAY be published by a vendor, or generated from a
product data sheet, as a YANG instance data file per {{RFC9195}}. An
Energy Management System or a planning tool can thereby learn the Power
State capabilities of a platform (which Components can sleep and how
much Power they save) at design or procurement time, before any
equipment is deployed. The supported Power States, and the figures for
them, can depend on the platform and its software release, so an
instance data file should identify the platform and software release it
applies to, using the name or description metadata of {{RFC9195}}.

When the Device is operational, the same data MAY instead be read from
the operational state datastore, using the identical schema defined
here. That data reflects the software release that the Device is running
and the Components actually installed. On a modular Device, the
Components present might change over time, for example when a line card
or a transceiver is inserted, removed, or replaced, and the advertised
capabilities change with them, whereas an instance data file describes a
given configuration.

## Identical Components Repeat Their Capabilities {#d-repetition}

Where many Components are identical, for example interfaces that carry
the same optic, their capability figures repeat, since the Power and
transition times are a property of the optic model and manufacturer, not
of the slot the optic occupies. Removing that repetition is an
optimization that would be ideal for the instance data file. A query of
the operational datastore returns one entry per Component, because the
datastore holds a separate instance for each; grouping those entries by
optic model and manufacturer would be convenient but is not expressible,
as described below. An instance data file is authored ahead of time, so
in principle it could carry each distinct optic model and manufacturer
once instead of once per Component.

Grouping Components by optic model and manufacturer is not expressible
with the RFC 9196 node-selector, which anchors each capability entry to
a Component. The node-selector is of type node-instance-identifier (RFC
8341), which follows the rules of a YANG instance-identifier
({{RFC7950, Section 9.13}}): its predicates may address only list keys,
and may be omitted. The {{RFC8348}} hardware component list is keyed
only by name, so one entry can select a single Component by name, or
every Component by omitting the predicate, but not the subset that
shares a given manufacturer and model. A predicate on a non-key leaf,
such as component\[model-name='400G-DR4-S'\], is not a valid
node-selector, and a Consumer cannot be expected to interpret it
consistently. {{RFC8348}} also defines no transceiver class and no
form-factor or transceiver-type leaf; its closest attribute, model-name,
is the config-false customer-visible part number and cannot serve as a
selector predicate in any case.

The underlying reason is that an instance data file carries data, that
is, instances of YANG nodes, and not a condition. "Apply these figures
to every Component whose manufacturer is X and model is Y" is a rule,
and the only place to express a rule is the node-selector, which is
keys-only. The same intent expressed as data, a self-contained record
whose leaves are the manufacturer, the model, and the capabilities,
would deduplicate, and the Consumer would match the manufacturer and
model against the hardware inventory. The module as published, however,
defines no list keyed by that pair, so no file can carry such a record
today.

In practice, therefore, an instance data file enumerates the
per-Component entries, including the duplicates. This is not such a
constraint from an automation point of view: the data is static and is
typically delivered as a vendor-generated instance data file
{{RFC9195}}, not hand-maintained. Where a Device is homogeneous, the
system-wide capability augmentation can carry the common per-Component
figures once.

# Relationship to Other Work {#relationship}

This document is deliberately narrow: it supplies the missing capability
layer that three existing efforts each assume but none provides in a
common form.

{{I-D.ietf-green-power-and-energy-yang}} reports, for a Component, the
Power State it is in now and its measured Power. This document adds the
static complement: the set of Power States that Component can enter and,
for each, its expected and maximum Power and the time to enter and exit
it, as well as the range of Power Cap limits it accepts, keyed to the
same hardware Component. A Consumer needs both: what the Component can
do, from this document, and its live status, from the Power and Energy
YANG module.

A Component's capability is not always sufficient on its own: whether a
low-power state may be entered can depend on other Components. A SerDes
(the serializer/deserializer behind a port or an optical module) can
sleep, for example, only when none of the SerDes lanes it drives are in
use. This document does not model such cross-Component dependencies,
which are out of scope ({{model}}); they are carried instead by the
Functional Enablement Relationship of
{{I-D.ietf-green-power-and-energy-yang}} (the enabling and enabled-by
identities), where a Component that is enabling others must remain
operational while any of them is in use. A Consumer therefore reads
both: the Power States a Component supports, from this document, and the
relationships between Components, from the Power and Energy YANG module.
{{example-serdes}} gives a worked example.

{{I-D.many-teas-power-steering}} and {{I-D.many-lsr-power-group}} define
a Power Conserving Path Placement Strategy and its IS-IS encoding, which
need to know which resources are sleep-capable and their Power Savings
Potential. With this capability model both become derived facts rather
than separately defined values: a Component is "sleep-capable"
(equivalently, power-saving capable) when it advertises a Power State
derived from `power-state-sleep`, so no separate capability flag is
needed for it, and its PSP for a given low-power state is simply the
difference between the `nominal-power` of `power-state-on` and the
`nominal-power` of that state. This difference is a static planning
baseline; the dynamic, load-dependent Power Savings Potential that a
real-time path placement acts upon is a different quantity and is out of
scope for this document (see {{op}}). Those documents can then reference
a single capability definition instead of carrying their own.

This capability model does not replace those mechanisms, and it does not
reduce what they must distribute. The load-dependent quantities they
carry, for example the Power Savings Potential actually available under
the current traffic or the sleeping bandwidth of a link, change with
network conditions and remain theirs to distribute. Because an IGP Link
State Database tolerates only slowly-changing state, an IGP encoding
such as {{I-D.many-lsr-power-group}} proposes to carry a static or
dampened value to avoid churn, while a real-time value is collected via
telemetry instead. What this document changes is narrower: the static
foundation those quantities build on, namely which Power States a
Component supports and the rated Power of each, is defined once here,
and is a natural source for the static value an IGP advertises, rather
than re-specified, with its own units and semantics, inside each
Consumer.

The Power and Energy YANG module reports, for a Component, a single
`nameplate-power` YANG leaf: the maximum continuous Power the Component
is designed to consume or deliver, as specified by the manufacturer. The
`nominal-power` and `max-power` advertised for the `power-state-on`
state in this model are realistic planning baselines that serve a
different purpose; they are not required to equal the Nameplate Power
(the `nominal-power` is typically lower). For a Component that consumes
Power, the Nameplate Power is the maximum Power that it is designed to
consume, so any `nominal-power` or `max-power` advertised for
`power-state-on` MUST be less than or equal to the corresponding
`nameplate-power` when the latter is reported, and the `nameplate-power`
MAY be used as a planning fallback where this model does not advertise
`power-state-on` values. This does not apply to a Component that
provides Power, such as a power supply, whose Nameplate Power is its
rated provided Power. For the other Power States, such as
power-state-sleep, the Power and Energy YANG module provides no rated
Power, only the Power measured at runtime; the rated values per Power
State are what this model adds.

# The Power State Capabilities Model {#model}

This module advertises the set of supported Power States and, for each,
the time to enter and exit it relative to power-state-on. The ordering
and legality of transitions between Power States are out of scope: this
document does not advertise which transitions are permitted, whether a
Component must pass through one Power State before entering another, or
the conditions under which a transition may be performed. Other
transition constraints, such as a limit on how often a Component may
change Power State, are not covered by this version, and dependencies
between Components are out of scope. Because the four transition times
are all relative to power-state-on, a direct transition between two
low-power states is not characterized, and a Consumer MUST NOT assume
that such a transition is possible, that it passes through
power-state-on, or that its duration is the sum of an exit time and an
entry time.

All nodes defined by this module are operational state (`config false`);
the Power State capabilities are therefore reported only in the
operational state datastore {{RFC8342}}. The module defines no
configuration data and does not appear in any configuration datastore.

The nominal-power and max-power values are optional. A Component MAY
advertise the Power States it supports with no Power value, in which
case a Consumer learns what the Component can do but not what each state
costs. A system-wide entry applies to every Component that has no
per-Component entry. A Component that has neither a per-Component entry
nor a system-wide entry has unknown capabilities, not zero Power.

Where present, nominal-power is the Power a Component is expected to
draw in a Power State, and max-power is the rated per-state ceiling, in
the spirit of Nameplate Power. Both are static approximations rather
than measurements, like the transition times: the Power actually drawn,
especially in power-state-on, depends on the offered load, the operating
temperature, and other environmental conditions, and is therefore
network-specific and time-varying.

A Component that supports a Power Cap
{{I-D.ietf-green-power-and-energy-yang}} can also advertise, in
supported-power-cap, the range of limits it accepts. With
{{I-D.ietf-green-power-and-energy-yang}}, an operator or a controller
requests a Power Cap, and the Device enforces it as requested or at the
closest value that the Component supports, but the requester cannot
learn that range in advance. This document fills that gap. The limits
are in milliwatts, the unit of the Power Cap in
{{I-D.ietf-green-power-and-energy-yang}}. The range applies to the
Component as a whole, not to a particular Power State. As for the Power
Cap of {{I-D.ietf-green-power-and-energy-yang}}, a limit applies to the
Power that the Component receives, including the Power of the Components
that it contains, unlike the `nominal-power` and `max-power` values
advertised in this document, which exclude them.

## Tree Structure {#tree}

The following tree diagram uses the notation defined in {{RFC8340}}.

~~~~ yangtree
{::include yang/ietf-power-state-capabilities.txt}
~~~~

## YANG Module {#module}

This module imports the system capabilities module of {{RFC9196}} and
the ietf-power-and-energy-types module of
{{I-D.ietf-green-power-and-energy-yang}}, for its `power-state`
identities. It also imports the ietf-yang-semver module of
{{I-D.ietf-netmod-yang-semver}}, to carry the version of each module
revision.

~~~~ yang
{::include yang/ietf-power-state-capabilities.yang}
~~~~
{: sourcecode-markers="true" sourcecode-name="ietf-power-state-capabilities@2026-12-11.yang"}

# Operational Considerations {#op}

Per-Component coverage may be partial: a Device MAY advertise Power
State capabilities for some Components and not others (incremental
deployment). A Component is covered if it has a per-Component entry or
if a system-wide entry applies to it. A total `nominal-power` or
`max-power` obtained by summing the Components is therefore complete
only when every Component in the relevant {{RFC8348}} subtree is
covered; otherwise it is a lower bound. A Consumer can determine
coverage by comparing the per-Component entries, and the system-wide
entry if present, against the {{RFC8348}} hardware inventory.

On a modular Device, inserting, removing, or replacing a Component, such
as a line card or a transceiver, changes the per-Component entries: the
Device adds, removes, or updates them in the operational state
datastore. A Consumer that relies on the advertised per-Component
capabilities therefore reads them again when the hardware inventory
changes, for example on the hardware-state-change notification of
{{RFC8348}}, which is generated when /hardware/last-change changes, or
through a YANG-Push on-change subscription {{RFC8641}}.

The time to enter and to exit a Power State can be significant and
varies between Components and between states, and it constrains how a
state can be used: a state that saves substantial Power but is slow to
exit may be unusable for a Component carrying latency-sensitive traffic,
for example a transition that must complete within milliseconds to be
hitless, or a line card whose 30-second return to full operation would
breach a service-level agreement. An Energy Management System should
weigh the exit time (and, for short idle windows, the entry time)
against the Energy Saving before selecting a low-power state. In
particular, it should compare `max-exit-time` against the applicable
restoration or latency threshold: a Power State whose Energy Saving is
attractive but whose exit time exceeds that threshold should not be
selected.

An operator MUST treat `nominal-power` as a planning baseline, not as a
measurement. Where a rated figure is unavailable, or too coarse for a
given purpose, a more precise value can be obtained by measurement: an
Energy Management System can observe the measured net Power of
{{I-D.ietf-green-power-and-energy-yang}}, that is,
power/received/instantaneous-power minus
power/provided/instantaneous-power, while the Component is in the
corresponding Power State, and use it to supply or refine the advertised
value. The measured net Power of a Component includes the Power of the
Components that it contains, for example a line card and its
transceivers. It is therefore compared with the sum of the
`nominal-power` values that the Component and the Components that it
contains advertise with the module defined in this document.

The dynamic, load-dependent Power Savings Potential that a real-time
path placement acts upon is out of scope for this static capability
model. In a distributed path-computation architecture the IGP is the
channel (e.g., {{I-D.many-teas-power-steering}} /
{{I-D.many-lsr-power-group}}), but because a Link State Database
tolerates only slowly-changing state those encodings propose to carry a
static or dampened value rather than the real-time one; a controller in
a centralized architecture can instead collect the real-time value via
telemetry. This document supplies the stable capability baseline on
which those mechanisms build.

A Component being capable of entering a low-power Power State does not
make it eligible to do so. A Consumer MUST NOT assume that a supported
low-power Power State may be entered at any given moment. Eligibility is
operator policy, for example excluding Components needed for N+1
protection, resilience or reserved capacity. It is a runtime decision,
taken by the Consumer's policy and configured through the control side
of the Power and Energy YANG module (e.g., a write to the admin leaf,
which the Device may accept or reject). Such policy is deliberately not
part of this static capability model and is out of scope here.

# Open Issues {#open-issues}

This section is to be removed before publication.

* Power State Set membership: {{I-D.ietf-green-framework}} lists, among
  the capabilities to discover, whether an Energy Object supports
  multiple Power State Sets. This module advertises the supported Power
  States as identities derived from the power-state base identity of
  {{I-D.ietf-green-power-and-energy-yang}}, which today defines only the
  Power States of the IEEE 1621 Power State Set, each derived directly
  from that base identity. Nothing in the advertised data therefore
  indicates to which Power State Set a Power State belongs, or whether a
  Component supports more than one Power State Set. Options include:

  *  revisiting, in {{I-D.ietf-green-framework}}, the need to discover
    whether an Energy Object supports multiple Power State Sets;

  *  stating that a single Power State Set, IEEE 1621, is supported for
    now;

  *  defining in {{I-D.ietf-green-power-and-energy-yang}} one base
    identity per Power State Set, from which its Power States derive, so
    that this module needs no change;

  *  adding a Power State Set indication to this module.

  To be discussed with the Working Group.

# Implementation Status {#implementation-status}

Note to the RFC Editor: please remove this section and the reference to
{{RFC7942}} before publication.

Arrcus implemented the ietf-power-state-capabilities YANG module of
draft-claise-green-capability-discovery-04 in its ArcOS software. The
capabilities are advertised per Component with the system capabilities
mechanism of {{RFC9196}}, in the operational datastore {{RFC8342}}.

# Security Considerations {#security}

This section is modeled after the template described in Section 3.7.1 of
{{RFC9907}}.

The "ietf-power-state-capabilities" YANG module defines a data model
that is designed to be accessed via YANG-based management protocols,
such as the Network Configuration Protocol (NETCONF) {{RFC6241}} and
RESTCONF {{RFC8040}}. These YANG-based management protocols (1) have to
use a secure transport layer (e.g., Secure Shell (SSH) {{RFC4252}}, TLS
{{RFC9846}}, and QUIC {{RFC9000}}) and (2) have to use mutual
authentication.

The Network Configuration Access Control Model (NACM) {{RFC8341}}
provides the means to restrict access for particular NETCONF or RESTCONF
users to a preconfigured subset of all available NETCONF or RESTCONF
protocol operations and content.

Some of the readable data nodes in this YANG module may be considered
sensitive or vulnerable in some network environments. It is thus
important to control read access (e.g., via get, get-config, or
notification) to these data nodes. Specifically, the following subtrees
and data nodes have particular sensitivities/vulnerabilities:

power-state-capabilities:
:  the set of Power States a Component supports and the nominal Power of
  each reveal which Components of a Device can be placed into a
  low-power state and how much Power that would save. An attacker with
  read access to this information can identify the resources whose
  repeated forced wake-up would cause the greatest Energy or thrashing
  amplification, or whose sleeping would most usefully be prevented to
  degrade capacity. This is the same exposure noted for the
  corresponding routing advertisements in {{I-D.many-lsr-power-group}}.

max-exit-time, and the other transition times:
:  where advertised, they reveal how long each Component takes to return
  to service, which an attacker can use to time forced wake-ups for
  maximum disruption or to single out the Components most costly to
  wake.

Read access to these nodes SHOULD be restricted. When the capability is
distributed as a YANG instance data file {{RFC9195}}, the file SHOULD be
handled with the same care as other platform capability inventories.

The transition times advertised here also help a requester, or a Device,
to detect Power State change requests that arrive faster than a
Component can complete a transition, a risk described in the Security
Considerations of {{I-D.ietf-green-power-and-energy-yang}}.

# IANA Considerations {#iana}

This document requests IANA to register the following URI in the "ns"
subregistry of the "IETF XML Registry" {{RFC3688}}:

~~~~
   URI:  urn:ietf:params:xml:ns:yang:ietf-power-state-capabilities
   Registrant Contact:  The IESG.
   XML:  N/A; the requested URI is an XML namespace.
~~~~

This document requests IANA to register the following YANG module in the
"YANG Module Names" subregistry {{RFC6020}} within the "YANG Parameters"
registry:

~~~~
   Name:       ietf-power-state-capabilities
   Namespace:  urn:ietf:params:xml:ns:yang:ietf-power-state-capabilities
   Prefix:     pscap
   Reference:  RFC XXXX
~~~~

# Acknowledgments {#ack}

This work builds directly on the Power and Energy YANG module, on the
terminology of {{I-D.ietf-green-terminology}}, and on the system
capabilities framework of RFC 9196.

The separation between static manufacturer data and live operational
readings, and the idea of delivering that static data as a YANG instance
data file, were introduced in {{I-D.opsawg-poweff}}. This document
realizes that intent using standardized mechanisms: anchoring to
{{RFC8348}}, augmenting {{RFC9196}}, and pre-deployment delivery per
{{RFC9195}}.

The authors thank Marisol Palmero, Qin Wu, Tony Li, Kim Mundel, Luis
Miguel Contreras Murillo, and Chongfeng Xie for their reviews and
comments on this work.

--- back

# Power Capabilities Examples {#example}

## Interface Power Capability Example {#example-interface}

The following JSON {{RFC7951}} instance data shows the Power State
capabilities of a single interface, the 100 Gigabit Ethernet port
"HundredGigE0/0/1", whose pluggable transceiver module uses the QSFP28
form factor (Quad Small Form-factor Pluggable, 28 Gb/s per lane),
reported as a per-Component capability against the operational state
datastore. It shows that the model applies at the interface level, the
granularity that a traffic-engineering Consumer such as
{{I-D.many-teas-power-steering}} cares about. For simplicity, this
example assumes that the inventory represents the port and its pluggable
transceiver module as a single Component, so the Power reported is that
of the port with its module. Where the transceiver is a separate
Component ({{d-anchor}}), the figures are advertised on the transceiver
Component and not on the port.

The interface supports two of the IEEE 1621 Power States reused from
{{I-D.ietf-green-power-and-energy-yang}}: `power-state-on` ("full power
on"), drawing a nominal 3 W (`max-power` 4 W), and `power-state-sleep`
("low-power state"), drawing a nominal 1 W (`max-power` 2 W). The
transition times are optional and are omitted here; the line card
example below shows them.

~~~~ json
========== NOTE: '\\' line wrapping per RFC 8792 ==========

{
  "ietf-system-capabilities:system-capabilities": {
    "datastore-capabilities": [{
      "datastore": "ietf-datastores:operational",
      "per-node-capabilities": [{
        "node-selector":
          "/ietf-hardware:hardware/component\
          \[name='HundredGigE0/0/1']",
        "ietf-power-state-capabilities:power-state-capabilities": {
          "supported-power-state": [{
            "power-state":
              "ietf-power-and-energy-types:power-state-on",
            "nominal-power": "3000",
            "max-power": "4000"
          },{
            "power-state":
              "ietf-power-and-energy-types:power-state-sleep",
            "nominal-power": "1000",
            "max-power": "2000"
          }]
        }
      }]
    }]
  }
}
~~~~

The long "node-selector" line is wrapped using the "\\\\" line-folding
strategy of {{RFC8792}}.

Power values are reported in milliwatts. The derived Power Savings
Potential of the sleep state is 3 - 1 = 2 W. This is a planning-time
estimate; the operational, load-dependent value is out of scope (see
{{op}}).

## Line Card Power Capability Example {#example-linecard}

The following instance data shows the Power State capabilities of two
Components of the same Device: a line card, "linecard-3", and a fabric
module, "fabric-0". Each Component is a separate `per-node-capabilities`
entry, selected by its own `node-selector`. The line card supports all
three IEEE 1621 Power States reused from
{{I-D.ietf-green-power-and-energy-yang}}, and this example also shows
their `max-power` and transition times. In `power-state-on` ("full power
on") it draws a nominal 200 W, with a rated `max-power` of 240 W; in
`power-state-sleep` ("low-power state") it draws a nominal 15 W
(`max-power` 25 W) and, relative to `power-state-on`, takes a typical
300 ms (up to 600 ms) to enter and a typical 800 ms (up to 2 s) to exit.
In power-state-off it draws no Power, and returning to power-state-on,
which requires booting the line card, takes a typical 2 minutes; these
values are illustrative. The fabric module advertises power-state-on and
power-state-sleep, drawing a nominal 120 W (`max-power` 150 W) when on
and a nominal 10 W (`max-power` 20 W) in the low-power state. The same
encoding, wrapped in an `instance-data-set` per {{RFC9195}}, could be
shipped by the vendor before deployment.

~~~~ json
{
  "ietf-system-capabilities:system-capabilities": {
    "datastore-capabilities": [{
      "datastore": "ietf-datastores:operational",
      "per-node-capabilities": [{
        "node-selector":
          "/ietf-hardware:hardware/component[name='linecard-3']",
        "ietf-power-state-capabilities:power-state-capabilities": {
          "supported-power-state": [{
            "power-state":
              "ietf-power-and-energy-types:power-state-on",
            "nominal-power": "200000",
            "max-power": "240000"
          },{
            "power-state":
              "ietf-power-and-energy-types:power-state-sleep",
            "nominal-power": "15000",
            "max-power": "25000",
            "typical-exit-time": 800,
            "max-exit-time": 2000,
            "typical-entry-time": 300,
            "max-entry-time": 600
          },{
            "power-state":
              "ietf-power-and-energy-types:power-state-off",
            "nominal-power": "0",
            "typical-exit-time": 120000
          }]
        }
      },{
        "node-selector":
          "/ietf-hardware:hardware/component[name='fabric-0']",
        "ietf-power-state-capabilities:power-state-capabilities": {
          "supported-power-state": [{
            "power-state":
              "ietf-power-and-energy-types:power-state-on",
            "nominal-power": "120000",
            "max-power": "150000"
          },{
            "power-state":
              "ietf-power-and-energy-types:power-state-sleep",
            "nominal-power": "10000",
            "max-power": "20000"
          }]
        }
      }]
    }]
  }
}
~~~~

From these values, the Power Savings Potential of the sleep state
(`power-state-sleep`) is derived by subtraction: 200 - 15 = 185 W,
consistent with the Power Savings Potential convention of
{{I-D.many-teas-power-steering}}. This is a planning-time estimate; the
operational, load-dependent value is out of scope (see {{op}}). For
completeness, the current Power State and the measured, load- and
temperature-dependent Power of the same line card are reported
separately by {{I-D.ietf-green-power-and-energy-yang}}, in the
energy-object bound to this Component through source-component-id: its
power-state/oper leaf gives the current Power State, and its net Power,
power/received/instantaneous-power minus
power/provided/instantaneous-power, gives the actual Power in operation.
That value includes the Power of the transceivers that the line card
contains; to compare it with the 200 W advertised here, the values
advertised by those transceivers are added to the 200 W (see {{op}}).

## SerDes and the Functional Enablement Relationship {#example-serdes}

A SerDes (serializer/deserializer) is the mixed-signal circuitry that
converts between the Device's parallel datapath and the serial signals
carried on the wire or fibre. Each serial path that a SerDes drives is a
SerDes lane. A port, an optical module or a fabric link is carried over
one or more SerDes lanes; for example, the link between a line-card ASIC
and the switching fabric is typically carried over several SerDes lanes.
One SerDes usually drives the SerDes lanes of several ports, and it can
enter a low-power state only when none of those SerDes lanes is in use,
that is, when none of the ports carried over them is in use. That
condition is a dependency between Components, which this document does
not model ({{model}}); it is expressed by the Functional Enablement
Relationship of {{I-D.ietf-green-power-and-energy-yang}}, with its
enabling and enabled-by identities.

First, this document advertises that the SerDes Component supports a
low-power Power State:

~~~~ json
{
  "ietf-system-capabilities:system-capabilities": {
    "datastore-capabilities": [{
      "datastore": "ietf-datastores:operational",
      "per-node-capabilities": [{
        "node-selector":
          "/ietf-hardware:hardware/component[name='serdes-0']",
        "ietf-power-state-capabilities:power-state-capabilities": {
          "supported-power-state": [{
            "power-state":
              "ietf-power-and-energy-types:power-state-on",
            "nominal-power": "5000",
            "max-power": "6000"
          },{
            "power-state":
              "ietf-power-and-energy-types:power-state-sleep",
            "nominal-power": "1000",
            "max-power": "1000",
            "typical-exit-time": 50,
            "max-exit-time": 200
          }]
        }
      }]
    }]
  }
}
~~~~

Second, the Power and Energy YANG module records that the SerDes is
enabling the two ports carried over its SerDes lanes, so each must be
idle before the SerDes can enter its low-power state:

~~~~ json
{
  "ietf-power-and-energy:energy-objects": {
    "energy-object": [{
      "id": "serdes-0",
      "source-component-id": "serdes-0",
      "relationship": [{
        "type": "ietf-power-and-energy-types:enabling",
        "peer": [
          { "id": "port-0/0" },
          { "id": "port-0/1" }
        ]
      }]
    }]
  }
}
~~~~

A Consumer combines the two: this document shows that serdes-0 can enter
a low-power state, and the Power and Energy model shows that it is
enabling port-0/0 and port-0/1. The SerDes may therefore be placed in
its low-power state only when both ports are themselves idle. The
capability stays in this document and the cross-Component dependency
stays in the Power and Energy model, consistent with the narrow scope of
this document.

# Changes {#changes}

Note to the RFC Editor: please remove this appendix before publication.

## draft-claise-green-capability-discovery {#changes-individual}

### Changes from 00 to 01 {#changes-00-to-01}

*  Added the "Applicability" and "Applicability to the GREEN Use Cases"
  sections, and an "Open Issues" section.

*  Two examples: an interface and a line card.

*  Added four per-power-state transition-time leaves (typical-exit-time,
  max-exit-time, typical-entry-time, and max-entry-time), typed by a new
  transition-time-ms typedef.

*  Removed the unit-multiplier leaf and the multiplier-based scaling;
  nominal-power and max-power are now expressed directly in Watts, to
  align with {{I-D.ietf-green-power-and-energy-yang}}, which removed the
  multiplier identities.

*  Corrected the reference to the operational power state leaf of
  {{I-D.ietf-green-power-and-energy-yang}} from power/oper to
  power-state/oper.

*  Distinguished nominal-power (the expected operating draw) from
  max-power (the rated per-state ceiling, the per-state counterpart of
  nameplate power), and clarified that the model is operational state
  (config false).

### Changes from 01 to 02 {#changes-01-to-02}

*  Refined the nameplate power and max-power definitions (Terminology
  and the YANG module): both are rated continuous ceilings, not an
  expected operating value and not a transient or inrush peak, and
  max-power is the per-power-state counterpart of nameplate power.
  Bumped the YANG module revision to 2026-09-22.

*  Clarified that the RFC 9196 "node" is a data node, and that each
  per-node-capabilities entry is bound to one hardware component through
  its node-selector.

*  Extended the line card example to two components, a line card and a
  fabric module, showing one per-node-capabilities entry per component.

*  Made explicit that a component is "sleep-capable" (power-saving
  capable) when it advertises a low-power power state, as a derived
  property rather than a separate capability flag.

*  Noted that transition times are relative to power-state-on, and that
  direct transitions between two low-power states are not modeled.

*  Stated explicitly in Operational Considerations that peak or inrush
  (transient) power and power-supply capabilities are not modeled, and
  that a power supply's own power is reported by the GREEN Power and
  Energy model.

*  Added Operational Considerations guidance to compare max-exit-time
  against the applicable restoration or latency threshold, not only
  weigh energy saving, when selecting a low-power state.

### Changes from 02 to 03 {#changes-02-to-03}

*  Noted in the Introduction that on high-speed platforms the pluggable
  optics can draw more power than the forwarding ASIC.

*  Added a definition of "consumer" in Terminology.

*  Trimmed Operational Considerations to operational guidance, moving
  the meaning of the nominal-power and max-power values, and the
  transition scope, into the model section.

*  Added a Design Overview subsection, Identical Components Repeat Their
  Capabilities.

*  Added, in Relationship to Other Work, that cross-component
  dependencies such as a SerDes are carried by the enabling and
  enabled-by relationships of {{I-D.ietf-green-power-and-energy-yang}}.

*  Added a SerDes example in {{example-serdes}}.

*  Noted in the Interface example that the port and its pluggable
  transceiver are treated as one component.

*  Stated in the Introduction that cross-layer coordination of
  energy-saving actions is out of scope.

*  Clarified that a capability entry applies only to the component it
  names, that an instance data file should identify the platform and
  software release it applies to, and that being capable of a low-power
  state does not make a component eligible to enter it.

*  Clarified that a system-wide entry applies to each component without
  a per-component entry (module revision 2026-10-26).

*  Removed the Open Issues on the system-wide augmentation and on
  optional transition durations.

### Changes from 03 to 04 {#changes-03-to-04}

*  Aligned with version -05 of {{I-D.ietf-green-power-and-energy-yang}}:
  power state set names follow its power-state identity hierarchy; the
  measured power to compare with the advertised values is the net power,
  instantaneous-power-received minus instantaneous-power-provided, which
  also grounds the rule that a component advertises its own values only;
  and the enabling and enabled-by identities are referred to as the
  functional enablement relationship.

*  Added the off state to the line card example ({{example-linecard}}).

*  Noted that a component is expected to support an on state and an off
  state {{I-D.ietf-green-framework}}.

*  Added an open issue on hardware limits on power state transitions,
  such as a minimum residency time or a limit on power cycling.

*  Solved the open issue on the nameplate power definition.

*  Added an open issue on the millisecond resolution of transition
  times.

*  Clarified, in the Introduction and the Terminology, that the admin
  leaf is configured by an operator and the oper leaf is reported by the
  device.

*  Added CODE BEGINS/CODE ENDS around the YANG module.

### Changes from 04 to 05 {#changes-04-to-05}

*  Removed the open issue on the millisecond resolution of transition
  times.

*  Added a YANG semantic version (0.1.0) to the YANG module, per
  {{I-D.ietf-netmod-yang-semver}} (module revision 2026-11-23).

*  Aligned the Security Considerations with the template of {{RFC9907}}
  and https://wiki.ietf.org/group/ops/yang-doctors-review.

*  Aligned the description of typical-exit-time with the other
  transition times.

*  Added a definition of capability to the Terminology, distinct from an
  entitlement or license grant (IVY WG).

*  Added the supported-power-cap container: the range of power cap
  limits that a component accepts.

## draft-ietf-green-capability-discovery {#changes-wg}

draft-ietf-green-capability-discovery-00 is identical to
draft-claise-green-capability-discovery-05, renamed after the Working
Group adoption.

### Changes from 00 to 01 {#changes-wg-00-to-01}

*  Changed nominal-power and max-power to milliwatts (uint64), aligned
  with nameplate-power.

*  Imported the power-state identities from the
  ietf-power-and-energy-types module.

*  Stated why the advertised values exclude contained components, in
  contrast with the containment convention of
  {{I-D.ietf-green-power-and-energy-yang}}.

*  Stated in the nominal-power and max-power descriptions that they
  exclude the Power of child components.

*  supported-power-cap: a limit applies to the power that the component
  receives, including the components that it contains, as for the Power
  Cap of {{I-D.ietf-green-power-and-energy-yang}}.

*  Relationship with nameplate-power: removed "upper Power limit"; the
  comparison does not apply to a component that provides power, such as
  a power supply.

*  Operational Considerations and the line card example: comparison with
  the measured values of {{I-D.ietf-green-power-and-energy-yang}} under
  its containment convention, with its new leaf names.

*  Removed the on and off state expectation of
  {{I-D.ietf-green-framework}}: a component lists only the power states
  that it supports.

*  Stated that the ordering and legality of transitions between power
  states are out of scope, and that a consumer must not derive a direct
  transition between two low-power states from the advertised transition
  times.

*  Clarified that, on a modular device, the advertised capabilities
  change with the installed components.

*  Operational Considerations: on a modular device, a consumer reads the
  per-component capabilities again when the hardware inventory changes.

*  Security Considerations: the advertised transition times help detect
  power state change requests that arrive faster than a component can
  complete a transition.

*  Added an open issue on Power State Set membership.

*  Removed the open issue on direct transitions between low-power
  states: transition times relative to power-state-on are sufficient.

*  Removed the open issue on hardware limits on power state transitions.

*  Module descriptions: the power-state-capabilities containers and
  grouping also cover the range of Power Cap limits.

*  Added the Implementation Status section.
