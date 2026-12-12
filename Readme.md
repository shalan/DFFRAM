# DFFRAM Compiler

The maintained compiler and current benchmarks are in **AUCOHL/DFFRAM**. That repository is the place to build a new DFFRAM macro or download pregenerated SKY130 views. [DFFRAM project README](https://github.com/AUCOHL/DFFRAM#readme) · [Macro downloads](https://github.com/AUCOHL/DFFRAM#available-macro-sizes) · [Compiler setup](https://github.com/AUCOHL/DFFRAM/blob/main/docs/Usage.md)

For 32-bit designs, the published 1RW1R benchmarks cover **128 × 32 (512 B)** and **256 × 32 (1 KiB)**. Both passed routed-gate simulation and have zero nominal antenna violations. The measured comparison with registered ORRAM includes die area, extracted timing, estimated workload power and the remaining electrical signoff violations. [Routed results and verification](https://github.com/AUCOHL/DFFRAM/blob/main/benchmarks/orram/receiver-diodes.md) · [siPath hard-macro examples](https://github.com/shalan/sipath/blob/main/plugins/dffram/README.md#use-a-child-in-a-parent)

## Using the historical fork

The code on this fork’s main branch comes from the 2021 development line. For that implementation, the original README includes its supported configurations, layout gallery and OpenRAM comparison. [Original fork README](https://github.com/shalan/DFFRAM/blob/48d917379e0b098b7eba56b6bc2b5c6454f4be14/Readme.md) · [Fork compiler details](./docs/Compiler.md) · [Fork interface specifications](./docs/md/Specs.md)

## Copyright and licensing

Copyright ©2020-2021 The American University in Cairo and the Cloud V Project.

Licensed under the Apache License, Version 2.0 (the "Open Source License");
you may not use this file except in compliance with the Open Source License.
You may obtain a copy of the Open Source License at the root of this repository
(see the file 'License') or at

> http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the Open Source License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the Open Source License for the specific language governing permissions and
limitations under the Open Source License.
