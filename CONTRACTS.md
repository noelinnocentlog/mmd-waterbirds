# File contracts

- Split: data/splits/seed_{n}.csv -> image_id, bird_label, background, group, subset (train/audit). All 4,795 official training images; row order is canonical.
- Features: features/X_raw_seed{n}.npy (4795x12288), features/X_emb_seed{n}.npy (4795x512), float32, rows in split-file order.
- Selections: selections/seed_{n}_{raw|emb}_{prototype|criticism|random}.json -> {"seed","representation","type","image_ids"} (audit ids only).
- Predictions: predictions/seed_{n}.csv -> image_id, true, pred, prob (prob = P(waterbird)); all audit images.
