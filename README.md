# attribute-dictionary

The [TAP Attribute Dictionary](attribute-dictionary.adoc) defines a dictionary
of common attributes used across various components of the TAP portfolio. The
authoritative Attribute Dictionary is abstract -- it cannot be used directly,
but is best thought of as a *library* that can be used to construct other
documents.

The eduPerson attributes  [TAP Attribute Dictionary JSON Representation](json-representation.adoc) will be incorporated into the Attribute Dictionary. For now they are in their [own document]{eduperson-entries.adoc)

The following types of documents are defined as part of the Core Schema library:

* **Representations**: Mappings of the Core Schema to a specific form, such as
  JSON, XML, or YAML.
  * [TAP Attribute Dictionary JSON Representation](json-representation.adoc) (TAD-JSON)

* **Profiles**: Selections of attributes from the Attribute Dictionary used for
  a particular purpose.

* **Protocols**: A specification for implementation, based on a Representation
  and perhaps a Profile. Of all the schema related documents, only Protocols are
  actually implementable in software.

As an example, the **eduPerson LDAP Schema** would be a *Protocol* that
references the *eduPerson Profile* and the *LDAP Representation*.
