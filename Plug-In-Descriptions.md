State as of: 2016/11/07
Not necessarily complete.



**Common Base Projects**:
* eu.hyvar.feature.data: model, grammar and utils for common basic data types
* eu.hyvar.dataValues.resource.hydatavalue: generated and adapted code from grammar for basic data types
* eu.hyvar.dataValues.resource.hydatavalue.ui: generated editor

* eu.hyvar.evolution: common model and utils for temporal elements (evolution)

* eu.hyvar.feature.expression: Model, grammar and utils for generic common base expression language
* eu.hyvar.feature.expression.resource.hyexpression: generated and adapted code from grammar for base expression language
* eu.hyvar.feature.expression.resource.hyexpression.ui: generated editor

***

**Feature Models**:
* eu.hyvar.feature: model and util code for temporal feature models
* eu.hyvar.feature.configuration: model and util code for configurations

* eu.hyvar.feature.graphical.base: Common base code for GEF editors for temporal feature model
* eu.hyvar.feature.graphical.editor: Graphical Editor for Temporal Feature Models (with evolution and attributes)
* eu.hyvar.feature.graphical.configurator: Graphical Editor to create configurations of Temporal Feature Models (supports evolution and feature attributes) and triggers variant generation of DeltaEcore (using configuration and mapping)

* eu.hyvar.feature.mapping: Model, grammar and utils for Mapping between feature model elements and Delta Modules (from DeltaEcore)
* eu.hyvar.feature.mapping.resource.hymapping: generated and adapted code from grammar for mappings
* eu.hyvar.feature.mapping.resource.hymapping.ui: generated editor

***

**Contextual Information and Validity Formulas**:
* eu.hyvar.context.information: model, grammar and utils for contextual information
* eu.hyvar.context.resource.hycontextinformation: generated and adapted code from grammar for contextual information
* eu.hyvar.context.resource.hycontextinformation.ui: generated editor

* eu.hyvar.context.information.value: model and utils for assigning values to contextual information

* eu.hyvar.context.validity_formulas: model, grammar and utils for validity formulas
* eu.hyvar.context.contextValidity.resource.hyvalidityformula: generated and adapted code from grammar for validity formulas
* eu.hyvar.context.contextValidity.resource.hyvalidityformula.ui: generated editor

***

**User Preferences**:
* eu.hyvar.preferences: Model and utils to define user preferences (weak constraints)

***

**Constraint language**:
* eu.hyvar.feature.constraint: model, grammar and utils for constraints on feature models and contextual information
* eu.hyvar.feature.constraint.resource.hyconstraints: generated and adapted code from grammar for constraints
* eu.hyvar.feature.constraint.resource.hyconstraints.ui: generated editor

***

**Exporter**:
* eu.hyvar.feature.exporter.hfm_exporter: Export to Hyper Feature Models and corresponding models (configurations, mappings etc.) (DeltaEcore)
* eu.hyvar.feature.exporter.hfm_exporter.rest: REST server for the DeltaEcore integration
* eu.hyvar.feature.exporter.hfm_exporter.rest.dummyclient: Client to test the REST server
* eu.hyvar.feature.exporter.hfm_exporter.ui: UI integration of DeltaEcore export

* eu.hyvar.reconfigurator.input: Export to HyVarRec (FM, Constraints, Contextual Infos, Validity Formulas, Preferences)
* eu.hyvar.reconfigurator.output.translation: Import from HyVarRec (New Configuration)
* eu.hyvar.reconfigurator.io.rest: REST Web service to trigger the translation from/to HyVarRec
* eu.hyvar.reconfigurator.input.rest.dummyclient: Client to test the REST server


***

**Miscellaneous Stuff**:
* eu.hyvar.feature.example_creation: Project to generate examples with UI support
* eu.hyvar.feature.validation.adapter: Integration with EMF Validation Framework