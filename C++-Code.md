# C++ Code

The language of choice for writing code and documentation is English
and you should not use other languages.

Do not use "underhanded names" (ones that begin with an underscore),
this convention is reserved to the compiler and standard library
implementations.

Class and structures names should be nouns, in mixed case with the
first letter of each internal word capitalized. Try to keep your class
names simple and descriptive. Use whole words. Avoid acronyms and
abbreviations, unless the abbreviation is much more widely used than
the long form, such as UDP or CAN. (eg UDPSocket).

Functions and member functions should be verbs, in mixed case with the
first letter lowercase and the first letter of each internal word
capitalized. (eg dumpRegisters).

Variable names should be short yet meaningful. All characters should
be lowercase with underscores separating words (eg. dry_run). The
choice of a variable name should be mnemonic, that is, designed to
indicate to the casual observer the intent of its use. One-character
variable names should be avoided except for temporary "throwaway"
variables. Common names for temporary variables are i, j, k, m, and n
for integers; c, d, and e for characters.

Member variables should be prefixed with "m_" (eg. m_handle) and
constant variables should be prefixed with "c_" (eg. c_max_size). The
names of preprocessor constants and macros should be all uppercase
with words separated by underscores (eg. MAX_BUFFER_SIZE). Indentation
is performed using the ASCII space character and never with ASCII
horizontal tabs. Each source file must start with the following
preamble, with one author per line and an optional sentence describing
his/her work in the file. The blank line after the comment box is
mandatory.

```c++
//***************************************************************************
// Copyright 2007-2013 Universidade do Porto - Faculdade de Engenharia      *
// Laboratório de Sistemas e Tecnologia Subaquática (LSTS)                  *
//***************************************************************************
// This file is part of DUNE: Unified Navigation Environment.               *
//                                                                          *
// Commercial Licence Usage                                                 *
// Licencees holding valid commercial DUNE licences may use this file in    *
// accordance with the commercial licence agreement provided with the       *
// Software or, alternatively, in accordance with the terms contained in a  *
// written agreement between you and Universidade do Porto. For licensing   *
// terms, conditions, and further information contact lsts@fe.up.pt.        *
//                                                                          *
// European Union Public Licence - EUPL v.1.1 Usage                         *
// Alternatively, this file may be used under the terms of the EUPL,        *
// Version 1.1 only (the "Licence"), appearing in the file LICENCE.md       *
// included in the packaging of this file. You may not use this work        *
// except in compliance with the Licence. Unless required by applicable     *
// law or agreed to in writing, software distributed under the Licence is   *
// distributed on an "AS IS" basis, WITHOUT WARRANTIES OR CONDITIONS OF     *
// ANY KIND, either express or implied. See the Licence for the specific    *
// language governing permissions and limitations at                        *
// https://www.lsts.pt/dune/licence.                                        *
//***************************************************************************
// Author: Ricardo Martins                                                  *
//***************************************************************************
```
