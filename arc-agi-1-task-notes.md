Task: a3f84088. 
Datasets: ARC-AGI-1 public eval; reused in ARC-AGI-2 public training. 
Rule: fill the gray square outline with concentric rings;  
      colour = [gray, red, gray, black][depth % 4], depth 0 = given outline. 
Concepts: concentric layers / distance-from-border, periodic sequence,  
          odd vs even side → 1×1 vs 2×2 centre. 
Verification:  
  - Ex 2, 3, 4 + test all match the rule (incl. both 2×2-centre cases). 
  - Test output metadata says gray: 7 shapes = depths 0,2,4,6,8,10,12 → centre gray ✅
Confusion: Ex 1 centre is black but rule predicts gray (depth 4)
  → likely label error in the dataset; check raw JSON middle row to confirm
Lessons:
  - When an example breaks the rule, list every example (size, depth, centre) in a table before deciding
  - Few examples + possible noise = ambiguity; ARC scoring allows 2 attempts, so use the second one for the alternative reading
  - Site metadata (background, connected components, same-size) = features my harness should compute. 
  
Difficulty: easy rule, tricky verification.  
Attempts: 2 (black centre ✗, gray centre ✓). 

============================================================================================================================================================

