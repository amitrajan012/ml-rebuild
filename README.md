# ml-rebuild

Rebuilding ML from first principles, in public — from backprop by hand to transformer internals and interpretability experiments. Part of a larger project: making ML make sense, with the intuition *and* the math.

## Structure

- `00-baseline/` — backprop from scratch (NumPy, verified against finite differences)
- `01-pytorch/` — clean training loops, no boilerplate frameworks
- `02-transformer/` — attention → multi-head → GPT, from scratch
- `03-interp/` — TransformerLens work, replications (induction heads, superposition), SAEs
- `notebooks/` — exploratory work

Each folder's README documents what was built, what broke, and what it taught.

## Environment

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```
