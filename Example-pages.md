# How to create example pages

Examples are created using the ``Instance`` keyword. For instance, 

```
Instance: MVP-with-onset
InstanceOf: PhenotypicFeature
Description: "PhenotypicFeature Example for mitral value prolapse with onset"
* id = "id.3"
* status = #active "active"
* subject = Reference(example-patient)
* code = $hpo#HP:0001634 "Mitral valve prolapse"
* value[x] = true
* effectiveDateTime = "2018-03-06"
```
Most of this is self-explanatory. Some element have options, such as the effective element
```
effective[x]
- effectiveDateTime
- effectivePeriod
- effectiveTiming
- effectiveInstant

```
In this case, just choose the option and used the corresponding name (``effectiveDateTime`` in this example).