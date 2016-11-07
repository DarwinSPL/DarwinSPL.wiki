State as of: 2016/11/07
Not necessarily complete.



**Common Base Projects**:
* _eu.hyvar.feature.data_: 

    model, grammar and utils for common basic data types

* _eu.hyvar.dataValues.resource.hydatavalue_:

    generated and adapted code from grammar for basic data types

* _eu.hyvar.dataValues.resource.hydatavalue.ui_:

    generated editor

* _eu.hyvar.evolution_:

    common model and utils for temporal elements (evolution)

* _eu.hyvar.feature.expression_:

    Model, grammar and utils for generic common base expression language

* _eu.hyvar.feature.expression.resource.hyexpression_:

    generated and adapted code from grammar for base expression language

* _eu.hyvar.feature.expression.resource.hyexpression.ui_:

    generated editor

***

**Feature Models**:
* _eu.hyvar.feature_:

    model and util code for temporal feature models
* _eu.hyvar.feature.configuration_:

    model and util code for configurations

* _eu.hyvar.feature.graphical.base_:

    Common base code for GEF editors for temporal feature model
* _eu.hyvar.feature.graphical.editor_:

    Graphical Editor for Temporal Feature Models (with evolution and attributes)
* _eu.hyvar.feature.graphical.configurator_:

    Graphical Editor to create configurations of Temporal Feature Models (supports evolution and feature attributes) and triggers variant generation of DeltaEcore (using configuration and mapping)

* _eu.hyvar.feature.mapping_:

    Model, grammar and utils for Mapping between feature model elements and Delta Modules (from DeltaEcore)
* _eu.hyvar.feature.mapping.resource.hymapping_:

    generated and adapted code from grammar for mappings
* _eu.hyvar.feature.mapping.resource.hymapping.ui_:

    generated editor

***

**Contextual Information and Validity Formulas**:
* _eu.hyvar.context.information_:

    model, grammar and utils for contextual information
* _eu.hyvar.context.resource.hycontextinformation_:

    generated and adapted code from grammar for contextual information
* _eu.hyvar.context.resource.hycontextinformation.ui_:

    generated editor

* _eu.hyvar.context.information.value_:

    model and utils for assigning values to contextual information

* _eu.hyvar.context.validity_formulas_:

    model, grammar and utils for validity formulas
* _eu.hyvar.context.contextValidity.resource.hyvalidityformula_:

    generated and adapted code from grammar for validity formulas
* _eu.hyvar.context.contextValidity.resource.hyvalidityformula.ui_:

    generated editor

***

**User Preferences**:
* _eu.hyvar.preferences_:

    Model and utils to define user preferences (weak constraints)

***

**Constraint language**:
* _eu.hyvar.feature.constraint_:

    model, grammar and utils for constraints on feature models and contextual information
* _eu.hyvar.feature.constraint.resource.hyconstraints_:

    generated and adapted code from grammar for constraints
* _eu.hyvar.feature.constraint.resource.hyconstraints.ui_:

    generated editor

***

**Exporter**:
* _eu.hyvar.feature.exporter.hfm_exporter_:

    Export to Hyper Feature Models and corresponding models (configurations, mappings etc.) (DeltaEcore)
* _eu.hyvar.feature.exporter.hfm_exporter.rest_:

    REST server for the DeltaEcore integration
* _eu.hyvar.feature.exporter.hfm_exporter.rest.dummyclient_:

    Client to test the REST server
* _eu.hyvar.feature.exporter.hfm_exporter.ui_:

    UI integration of DeltaEcore export

* _eu.hyvar.reconfigurator.input_:

    Export to HyVarRec (FM, Constraints, Contextual Infos, Validity Formulas, Preferences)
* _eu.hyvar.reconfigurator.output.translation_:

    Import from HyVarRec (New Configuration)
* _eu.hyvar.reconfigurator.io.rest_:

    REST Web service to trigger the translation from/to HyVarRec
* _eu.hyvar.reconfigurator.input.rest.dummyclient_:

    Client to test the REST server


***

**Miscellaneous Stuff**:
* _eu.hyvar.feature.example_creation_:

    Project to generate examples with UI support

* _eu.hyvar.feature.validation.adapter_:

    Integration with EMF Validation Framework