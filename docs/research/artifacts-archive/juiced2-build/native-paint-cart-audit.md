# Native paint cart binding

Source821C48C0/821C4F00 enumerates families0gloss,1metallic,2flake,3pearl,4matt,5thinfilm. Native prices are3000,5000,12000,12000,7500,20000 respectively.821C5E20 writes the selected family price into a single paint cart record; RGB and family are not separate purchases.821C6650 previews the72-byte material record; checkout821C4F00 subtracts821C83E8 cart total via822191A0 and copies the paint record through820EFCD0.

Core now quotes one `paint` cart item for any RGB/family change, uses these six prices, and removing it restores RGB and finish together. `matte` is retained as an old-save spelling of native matt. Other historic reconstruction finishes (including chrome) retain the previous compatibility charge (500 RGB change plus250 finish change) explicitly unbound to native source; chrome is not thinfilm and is no longer a source-backed selectable family. Native72-byte multi-channel material persistence/render execution remains the next binding task.

Evidence source catalog: presentation/native-paint-families.json and recover_paint_families.py outputs owned by asset pipeline. Focused six-family test checks one item, exact wallet debit, remove restoration and save/reload. Full core suite75/75 passed before subsequent race-controller work.

NativePaintRecord is now persisted optionally with all exact typed channels plus72byte big-endian representation. Typed edits refresh the byte representation and synchronize legacy primaryRGB/family. PrimaryRGB offset4 despite uniform colour2; secondary28/colour1; fleck16. Offset64 is FLOAT32 (stfs1.0 and floatuniformsetter), not bool. No native coefficient seed is fabricated; old saves retain None.
