# locally
mkdir alpha-prowlers-docs
cd alpha-prowlers-docs

cat > README.md <<'EOF'
# alpha-prowlers-docs

I’m Syed Adil, early project contributor & blockchain enthusiast.

This repo contains:
- Testnet setup guides (Haust and others)
- Node run notes, monitoring tips
- Faucet claiming scripts & small utilities
- Research notes and how-tos

## Getting started
- See `docs/haust-node-setup.md` for a step-by-step node setup.
- Open an issue for corrections or contributions.

## License
MIT
EOF

git init
git add README.md
git commit -m "Initial commit: add README"
# create repo on GitHub and push
gh repo create alpha-prowlers-docs --public --description "Alpha Prowlers docs and testnet notes" --source=. --remote=origin --push
