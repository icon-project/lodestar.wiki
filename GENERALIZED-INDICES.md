Generalized indices(gIndex): https://ethereum.org/en/developers/docs/data-structures-and-encoding/ssz#generalized-indices

# Tools
## gindex
Get gIndex of BeaconState field from [link](https://github.com/ethereum/consensus-specs/issues/2179#issuecomment-1399477411)
```shell
python3 -m venv venv
. venv/bin/activate

pip install "git+https://github.com/ethereum/consensus-specs@dev"
```
```python
import eth2spec.deneb.mainnet as deneb_spec # change this to eth2spec.capella.mainnet if you are loading a Capella state!
import eth2spec.capella.mainnet as capella_spec
from remerkleable.core import Path
from remerkleable.tree import merkle_hash
import os


# We can navigate to any part of the state, and create a generalized index for it,
# to do merkle navigation with on the raw binary tree that backs the state.
# merkle_path = Path(spec.BeaconState) / 'validators' / 123 / 'withdrawal_credentials'
merkle_path = Path(capella_spec.BeaconState) / 'latest_execution_payload_header' / 'receipts_root'
target_gindex = merkle_path.gindex()
print(f"{merkle_path.path} gindex: {target_gindex}")

merkle_path = Path(deneb_spec.BeaconState) / 'latest_execution_payload_header' / 'receipts_root'
target_gindex = merkle_path.gindex()
print(f"{merkle_path.path} gindex: {target_gindex}")
```

