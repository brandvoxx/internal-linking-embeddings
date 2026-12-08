# Internal Linking with Embeddings

A Streamlit app that finds internal link opportunities from page embeddings. It compares pages by cosine similarity, checks which pairs already link, and ranks the gaps by an opportunity score.

## Inputs

Upload one combined sheet or separate files. CSV and Excel both work.

| File | Where it comes from | What it adds |
| --- | --- | --- |
| Embeddings | Screaming Frog > Bulk Export > AI tab | Page vectors. Needs Address and Embedding columns. |
| Internal links | Screaming Frog > Bulk Export > Links > All Internal Links | Shows which pairs already link |
| GA4 export | Sessions per page | Traffic demand in the score |
| Ahrefs or Semrush export | Referring domains per page | Authority in the score |

In a combined sheet the app also detects Inlinks, Sessions, Engaged Sessions and Intent columns.

## Settings

- **Embedding provider**: Gemini or OpenAI. It must match the provider used in the Screaming Frog crawl.
- **Similarity range**: 0.70 to 0.95 by default
- **Max suggestions per page**: 5 by default
- **Skip already linked pairs**: on by default
- **Intent classification**: from URL patterns such as `/blog/:blog`, or from an Intent column in your file
- **Viability weights**: one weight per link direction, for example Blog to Product or Case Study to Product. Set a weight to 0 to exclude that direction.

## Output

A results table and `internal_link_opportunities.csv` with source and target URLs, cosine similarity, opportunity score and an Already Linked flag. Sort by Opportunity Score and filter Already Linked = False to see the gaps first.

## Run it

```bash
pip install -r requirements.txt
streamlit run uc-2-il.py
```

## Related apps

- [Internal Linking with Embeddings](https://github.com/brandvoxx/internal-linking-embeddings)
- [Keyword Mapping with Embeddings](https://github.com/brandvoxx/keyword-mapping-embeddings)
- [Content Clustering with Embeddings](https://github.com/brandvoxx/content-clustering-embeddings)
- [Hreflang Mapping with Embeddings](https://github.com/brandvoxx/hreflang-mapping-embeddings)
- [SF Semantic Analyzer](https://github.com/brandvoxx/sf-semantic-analyzer)

## License

MIT. See [LICENSE](LICENSE).
