# RAG visuel sur catalogue PDF

Retrouve un produit dans un catalogue PDF à partir d'une photo, puis fait rédiger une réponse par Gemini à partir de la fiche du produit.

**Pipeline :** PyMuPDF (extraction des images et des fiches) → SigLIP2 (Hugging Face) → Chroma via LangChain → Gemini.

## Installation

```bash
uv sync
```

Crée un fichier `.env` à la racine :

```
GOOGLE_API_KEY=ta_cle
```

Place ton catalogue à la racine sous le nom `catalogue_EcomNet.pdf`.

## Utilisation

```bash
uv run indexer.py                        # indexe le catalogue (une seule fois)
uv run streamlit run app.py              # interface web
uv run rag.py --texte "des chaussettes"  # recherche par phrase en terminal
```