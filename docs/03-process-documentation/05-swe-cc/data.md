---
sidebar_position: 2
---
# Process data

## Inputs
### CGM

The CGM is in CGMES format. It follows specific file naming conventions that are used to automatically feed the platform when
new files appear on the FTP server.
- The D2CC process is based on D2CF files that follow the file naming convention: **YYYYMMDD**T**hhmm**Z\_2D\_**ttt_pp_vvv**.xml
- The IDCC 1st run process is based on DACF files that follow the file naming convention: **YYYYMMDD**T**hhmm**Z\_1D\_**ttt**\_**pp**\_**vvv**.xml
- The IDCC 2nd run process is based on IDCF files that follow the file naming convention: **YYYYMMDD**T**hhmm**Z\_**xx**\_**ttt**\_**pp**\_**vvv**.xml

Where:
- **YYYY** is the timestamp year
- **MM** is the timestamp month
- **DD** is the timestamp day in month
- **hh** is the timestamp hour
- **mm** is the timestamp minutes (usually 30)
- **T** and **Z** are fixed letters indicating that the time format is in UTC time
- **xx** is ???
- **ttt** is the reference to the TSO (RTEFRANCE, REE or REN)
- **pp** is the CGMES profile (EQ, TP, SSH or SV)
- **vvv** is the file version

> **?** Open question: Check what xx stands for

Each CGMES profile for each country is zipped.

Additionally, two files named **YYYYMMDD**T**hhmm**Z\_ENTSOE\_EQBD\_**vvv**.xml and **YYYYMMDD**T**hhmm**Z\_ENTSOE\_TPBD\_**vvv**.xml
(with the conventions described above) are needed to complete the network description. These two files, called boundary sets, are uploaded less
frequently as they contain permanent definitions of the equipments and topology in the boundaries of the region.

For a detailed description of the CGMES format, you can refer to the format specification published on [ENTSO-E website](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/),
or further explanations on [PowSyBl website](https://powsybl.readthedocs.io/projects/powsybl-core/en/stable/grid_exchange_formats/cgmes/index.html),


### CRAC

The merged CRAC file must be named as follows: 10VCORSWEPR-ENDE_18V0000000005KUU_SWE-CRAC-B15-A48-F011\_**YYYYMMDD**-**bbb**.xml

Where:
- **YYYY** is the timestamp year
- **MM** is the timestamp month
- **DD** is the timestamp day in month
- **bbb** is the file version.

The CRAC is in CIM format, described in the [related OpenRAO documentation](https://powsybl.readthedocs.io/projects/openrao/en/latest/input-data/crac/cim.html).

The implementation of the format for the process is defined in the [CIM CRAC user guide](/docs/03-process-documentation/06-special-features/crac-user-guide.md).

### GLSK

The merged GLSK file must be named as follows: 10VCORSWEPR-ENDE_18V0000000005KUU_SWE-GLSK-B22-A48-F008\_**YYYYMMDD**-**bbb**.xml

Where:
- **YYYY** is the timestamp year
- **MM** is the timestamp month
- **DD** is the timestamp day in month
- **bbb** is the file version.

The GLSK is in CIM format, described in the [related OpenRAO documentation](https://powsybl.readthedocs.io/projects/entsoe/en/v2.10.0/glsk/glsk-cim.html).

#### General description

#### GLSK types
##### Proportional

This GLSK type is defined with a _businessType_ B42 in a unique _SKBlock_TimeSeries_ (containing no reference to any generator). The _measurement_Unit.name_ used for these GLSKs is C62, which is the UN/CEFACT code representing "one" / dimensionless ratio (percentage / proportional factors).

The full description of the GLSK CIM is available in the [related OpenRAO documentation](https://powsybl.readthedocs.io/projects/entsoe/en/v2.10.0/glsk/glsk-cim.html) and in [Generation and Load Shift Key document UML model and schema (entsoe.eu)](https://eepublicdownloads.entsoe.eu/clean-documents/EDI/Library/cim_based/schema/Generation_and_Load_Shift_Key_document_UML_model_and_schema_v2.3.pdf).

##### Merit order GLSK: Generation nodes shift according to different merit order lists for up and down shifting

This GLSK type is defined with a _businessType_ B45, defined in one _SKBlock_TimeSeries_ for each generator. The generator is identified as a _RegisteredResource_, containing a _resourceCapacity.minimumCapacity_ and a _resourceCapacity.maximumCapacity_.
AN _attributeInstanceComponent.position_ defines the merit order.

#### Implementation in SWE

##### French GSK

The French GSK is defined as a proportional GSK block. It contains nodes referencing only the node name. The active power shift is distributed proportionally across all participating French generators.

##### Spanish GSK

The Spanish GSK is defined as a merit order GSK.

##### Portuguese GSK

The Portuguese GSK is defined as a merit order GSK.

## Hardcoded data

### RaoParameters

The computations are based on parameters, described in the [OpenRAO documentation](https://powsybl.readthedocs.io/projects/openrao/en/latest/parameters.html).

The values of the parameters for the SWE processes are defined in the [gridcapa-deployment configuration](https://github.com/farao-community/gridcapa-deployment/blob/master/configuration/swe-runner-itools-config.yml).
Compared to this list, a few parameters might be modified during the computation, directly in the code.
Others, if not defined, are set to the default values listed in the documentation.

### CracCreationParameters

Some data is hardcoded in a CracCreationParameters.json file, that is read during the process.
This file contains the following information:
- range actions groups, to define that the range actions on the HVDC should be aligned,
- range action speeds, to simulate automatons in a realistic order,
- timeseries mRIDs, to split the CRAC following the borders,
- information for voltage monitoring: states, thresholds, contingency names and monitored network element IDs.
- some parameters (RA usage limits per instant).

For more detailed information, read the [related OpenRAO documentation](https://powsybl.readthedocs.io/projects/openrao/en/stable/input-data/crac/creation-parameters.html#cim-specific-parameters).

### SwePreprocessorParameters

The SwePreprocessorParameters.json file contains information for the creation of the HVDC line from the equivalent model:
- ID and electrical data of the HVDC line,
- data on the VSC stations to be created,
- ID of the elements of the equivalent model (groups, loads and AC lines),
- some parameters.

The content is [here](https://github.com/farao-community/gridcapa-swe/blob/master/gridcapa-swe-runner-app/src/main/resources/hvdc/SwePreprocessorParameters.json).

### Configmap

The configmap contains the IDs of the PSTs that should be removed from the regulation.

The content is [here for D2CC](https://github.com/farao-community/gridcapa-deployment/blob/master/k8s/bases/swe-d2cc/swe-d2cc-runner-configmap.yaml),
[here for IDCC run 1](https://github.com/farao-community/gridcapa-deployment/blob/master/k8s/bases/swe-idcc/swe-idcc-runner-configmap.yaml) and
[here for IDCC run 2](https://github.com/farao-community/gridcapa-deployment/blob/master/k8s/bases/swe-idcc-idcf/swe-idcc-idcf-runner-configmap.yaml).

## Outputs

### CGMs

For each border and each direction, the CGM of the last secure exchange level is exported in CGMES format.
On demand, the CGM at the first unsecure exchange value can also be exported.

Before the export, the preventive remedial actions (PRAs) are applied to the CGMs.

### CNE files

For each border and each direction, the CNE file of the first unsecure computation is exported in CIM format, see [related OpenRAO documentation](https://powsybl.readthedocs.io/projects/openrao/en/latest/output-data/swe-cne.html).
This file contains the detail of the RAO computation, including the flows and thresholds on the CNECs and the applied RAs. It also contains the results of the angle monitoring (for the Spain-Portugal border).
Optionally, the last secure CNE can also be exported.

The implementation of the format for the process is defined in the [CIM CNE user guide](/docs/03-process-documentation/06-special-features/cne-user-guide.md).

### Voltage check results

For the border between France and Spain, the results of the voltage check are exported in JSON format. They contain the status of the computation (SECURE, UNSECURE, FAILURE) and the list of the unsecure constraint elements.

### TTC file

The highest secure exchange value for each evaluated border and direction (validated by the dichotomy and post-treatments) is exported into an XML file (`TtcDocument`), containing inside `Additional_info/physical_echanges` the border direction (from/to) and the value of the TTC.