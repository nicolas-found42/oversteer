# Obliterator final lap score

Native82114840 computes its observed drift lap156 from active racer maximum lap372 plus1, clamped to the configured lap goal at racer12->20. It only checks/resets banked124 and live92 when that clamped lap value changes. The value already equals the configured goal during the final lap; final completion therefore does not clear its score. The helper is retained as core-native-82114840.cpp.txt. Exact final-race quota dispatch remains a separate source boundary; the reconstruction retains the documented every-lap quota requirement.

Core previously reset the score on every completed lap, including the last, producing an incorrect zero in Obliterator Results and goal observations. It now resets only when another lap remains, preserving the final lap score without inventing an aggregate across laps. A real native Sydney four-lap qualifier regression first failed the new final-score assertion, then passed after the focused correction; all four pre-reset quota assertions remain. No vehicle force, timer, input or Endurance scoring equation changes.

The original tested80 source/content checkpoint remains immutable in core-checkpoints/core80-e418. Existing actual career records with zero final Obliterator score document the older behavior and are not rewritten.
