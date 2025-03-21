Hi! You would like to add and contribute a molecule to the database then this is the tutorial for you. In this tutorial we are going to add dithiolane to the MIR. For this tutorial please create a branch and an issue for your molecule and submit as a pull request (PR) when complete. 

An demo Pull Request can be found here: https://github.com/mackerell-lab/Molecular-Interaction-Rules/pull/3. 

![image](https://github.com/user-attachments/assets/ac666ff6-c52d-4661-85ba-fddf40c0dcf0)

#### Step 1: Smiles to Z-Matrix

Head to the https://github.com/wutobias/r2z repository to generate a Z-Matrix from an RDKit Molecule and then optimize the z-matrix with the psi4 package. 

```python

import psi4

def optimizer(zmatrix, name):

    universe = psi4.geometry(zmatrix)
    universe.update_geometry()

    psi4.core.set_output_file('%s.out' % name, False)

    try:
        psi4.optimize(
            'mp2/aug-cc-pvdz',
            molecule=universe
        )
    except:
        psi4.optimize(
            'hf/6-31g*',
            molecule=universe
        )
    universe.update_geometry()
    universe.print_in_input_format()

optimize(zmatrix, 'dithiolane')

```

The output is something like this:

```python
    S
    S             1    2.149279
    C             2    1.841585      1   94.968113
    C             3    1.528748      2  108.100825      1  -28.245614
    H             4    1.104329      3  110.128933      2  173.112895
    H             4    1.100962      3  109.878937      2  -66.619289
    C             1    1.841585      2   94.968048      3   -0.000393
    H             7    1.101155      1  106.219872      2  148.923467
    H             7    1.100915      1  109.474212      2  -92.847032
    H             3    1.101155      2  106.219902      1 -148.922791
    H             3    1.100915      2  109.474152      1   92.847741
```

The next two steps is to add the virtual atom to mark the specific interaction and turn the z-matrix into our format:

```python

S11
S12  S11  2.1492
C11  S12  1.8415    S11   94.9681
C12  C11  1.5287    S12  108.1008    S11  -28.2456
H11  C12  1.1043    C11  110.1289    S12  173.1128
H12  C12  1.1009    C11  109.8789    S12  -66.6192
C13  S11  1.8415    S12   94.9680    C11   -0.0003
H13  C13  1.1011    S11  106.2198    S12  148.9234
H14  C13  1.1009    S11  109.4742    S12  -92.8470
H15  C11  1.1011    S12  106.2199    S11 -148.9227
H16  C11  1.1009    S12  109.4741    S11   92.8477
X11  S11  1.0000    S12   90.0000    C11    0.0000
```

#### Step 2: Determine Functional Group Classification

The first would be to head into the "Molecular Interaction Rules" directory where all the molecular coordinate information is. 

<img width="1379" alt="Screenshot 2025-03-17 at 10 10 32 AM" src="https://github.com/user-attachments/assets/0197116a-fd6a-4db8-9597-079a6dccc08d" />

The first classifier is whether the molecule you want to add is an `ion` or a `molecule`. For dithiolane it is a molecule. 

<img width="1110" alt="Screenshot 2025-03-17 at 10 10 40 AM" src="https://github.com/user-attachments/assets/5237c7de-7a8d-4592-a9f3-de3b57af95dd" />

The second classifier is whether it is aromatic. Since dithiolane is not we go into the non-aromatics. 

<img width="1116" alt="Screenshot 2025-03-17 at 10 10 50 AM" src="https://github.com/user-attachments/assets/aac2613a-3985-41d6-a608-3cac75159b1b" />

The last classifier is the functional group classification which for this particular is the organosulfur based compounds:

<img width="1107" alt="Screenshot 2025-03-17 at 10 10 57 AM" src="https://github.com/user-attachments/assets/3184394d-4003-4856-afc1-0e8de18901b1" />

With the file directory looking like this:

<img width="1114" alt="Screenshot 2025-03-17 at 10 11 03 AM" src="https://github.com/user-attachments/assets/21bb471a-f53b-461c-b9d5-f7990442992d" />

#### Step 3: Add the Molecule

Create a file called `dithiolane.py` and fill the contents with this:

```python
#!/usr/bin/env python3
#
# Lennard-Jones-Drill-2: Dithiolane
# ---------------------------------

# Imports
# -------

import textwrap

class Dithiolane(object):

    def __init__(self):

        self.resi_name = 'MESH'

    def get_monomer_a_species(self):

        '''

        Get the Monomer A Species

        '''

        monomer_a_species = {
        }

        return monomer_a_species

    def get_sulphur_hetereoatom(self):

        zmatrix = '''\
            S11
            S12  S11  2.1492
            C11  S12  1.8415    S11   94.9681
            C12  C11  1.5287    S12  108.1008    S11  -28.2456
            H11  C12  1.1043    C11  110.1289    S12  173.1128
            H12  C12  1.1009    C11  109.8789    S12  -66.6192
            C13  S11  1.8415    S12   94.9680    C11   -0.0003
            H13  C13  1.1011    S11  106.2198    S12  148.9234
            H14  C13  1.1009    S11  109.4742    S12  -92.8470
            H15  C11  1.1011    S12  106.2199    S11 -148.9227
            H16  C11  1.1009    S12  109.4741    S11   92.8477
            X11  S11  1.0000    S12   90.0000    C11    0.0000
        '''

        atom_name = []
        return textwrap.dedent(zmatrix), atom_name

    def get_monomer_a(self):

        zmatrix = '''\
        '''

        atom_name = [
        ]

        return textwrap.dedent(zmatrix), atom_name

    def get_monomer_b_species(self):

        monomer_b_species = {
        }

        return monomer_b_species

    def get_monomer_b(self):

        zmatrix = '''\
        '''

        atom_name = [
        ]

        return textwrap.dedent(zmatrix), atom_name
```

Where the `z-matrix` and the atom names are generated. Commit your file and save the changes.

#### Step 4: Register the Molecule in the Database

In `molecular_database.py` and `molecular_interaction_rules/__init__.py`, add this line in the organosulfur section:

```
from molecular_interaction_rules.molecules.non_aromatic.organosulfur.dithiolane import Dithiolane
```

#### Step 5: Create a Pull Request with your molecule and it's that simple :)

Add `anmolecule`, `mackerell`, or `sulstice` as reviewers for your PR to perform testing and for quality assurance. 

<img width="1389" alt="Screenshot 2025-03-17 at 10 24 43 AM" src="https://github.com/user-attachments/assets/a7ac2feb-d754-4061-9f64-b1e3fde33a95" />



