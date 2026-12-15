# Detailed Characteristics of Form-Fit-Function
## Form
Definition : “The configuration, including dimensions, mass, weight, and other visual parameters that uniquely characterize an item.”

Refers to the shape, size, dimensions, mass, and visual appearance of a part.  Includes physical parameters such as the external outline, packaging type, and the height profile of the component.

## Fit
Definition : “The ability of an item to physically interface with, connect to, or become an integral part of another item.”

Fit is about the part’s ability to interface with the surrounding system. How it connects or mates with other parts, whether on the PCB or mechanically. For electronic components on a board, “fit” typically means the PCB footprint compatibility and alignment with any sockets or board layout.

Also includes insertion orientation and alignment constraints (e.g. locking features)

## Function
Definition : “The action(s) or purpose(s) that an item is designed to perform.”

Refers to what the component does or performs: its electrical behavior, output, performance parameters.  Includes electrical characteristics like voltage ratings, speed, impedance, logic levels, and feature set.  Also includes control protocols, thermal behavior, and embedded features like programmable memory or safety protections.

Per the FFF principle under SAE/EIA-649, the test is whether the part is interchangeable without any change to the surrounding design — not whether it is "at least as good." For example, a faster switching speed is an improvement on paper but can increase radiated emissions and break EMC margins; a lower thermal resistance can change the thermal profile the design was validated against.  A higher max temperature rating on a part that never sees that temperature is acceptable.

In practice, the question to ask is: "Does my design depend on the old value, and does the new value change what the design sees?" If yes → not FFF-compatible, regardless of the direction of the change.

# Compatibility types
| Compatibility type | Form | Fit | Function |
|--------------------|------|-----|----------|
| Drop-in replacement| ✅   | ✅  | ✅       |
| pin-to-pin compatible | ✅| ✅  | 🛑      |
| Functionally equivalent | 🛑 | 🛑 | ✅ |

# Key parameters for cross-referencing
[Octopart](https://octopart.com/) and [TrustedParts](https://www.trustedparts.com/en) provide excellent key parameters.  Digikey has good data, but no good distinction of key parameters.

## Electrical parameters
Electrical parameters are non-negotiable, substitutes must meet or exceed critical specs. 

## Mechanical parameters
Engineers often refer to JEDEC outlines and datasheet drawings to validate mechanical fit.

## Environmental parameters
Operating/storage temperature ranges, humidity, shock/vibration tolerance, thermal resistance, and MTBF/FIT data.

## Regulatory parameters
Regulatory and Compliance Parameters: These encompass RoHS and REACH compliance, UL or CSA certifications, CE/FCC markings, and industry-specific approvals (e.g., ISO 13485, AS9100).

# Practical cross-referencing
* [Digikey's cross reference tool](https://www.digikey.be/en/cross-reference)
* SiliconExpert cross reference
* [X-refs](https://www.x-refs.com/index.html)

# Envelope specs & reference MPN
* Envelope specs are helpful for the design engineer who needs to select a part to add in the schematic design.  When creating a new part, the envelope specs are copied from the reference MPN.  The envelope spece are (a subset of) the key parameters of the part.
* The reference MPN remains the reference even when it goes obsolete.
* For adding second sources, new MPNs should always be compared to the reference MPN.  If a key parameter is added later on, the envelope spec's value for that parameter will be the value of the original part.
* It must be clear in the IPN which of the MPNs is the reference MPN.
* The datasheet for the IPN will be the datasheet from the reference MPN.
* A new design should still work with the reference MPN mounted.

# Reference
* [Expert Guide to Cross-Referencing Electronic Components](https://www.x-refs.com/blog/posts/expert-guide-to-cross-referencing-electronic-components/)