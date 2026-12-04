# AI Usage Log

**Tool used throughout:** Claude (Anthropic)

| # | What I asked Claude for | What I kept / changed |
|---|---|---|
| 1 | Help structuring the GitHub repo around the course rubric (folders, README sections) | Kept the folder structure as suggested; wrote the actual README content myself based on my own project |
| 2 | Code suggestions for the Google Colab notebook (downloading PKLot, installing YOLOv8, launching training) | Kept the overall approach; ran everything myself and verified every result before trusting it |
| 3 | Help diagnosing why training in Colab was slow | Followed the suggestion to switch the Colab runtime from CPU to GPU — fixed the issue myself by changing the runtime setting |
| 4 | Help interpreting the training metrics (mAP50, mAP50-95, inference speed) | I read and verified the actual numbers from my own training run; Claude only helped me understand what each metric means |
| 5 | Help debugging why the vehicle-type model only succeeded on ~14% of cropped images | I ran the actual test myself, including the upscaling attempt; Claude helped me reason about why small/occluded crops are hard for a general-purpose detector |
| 6 | Help deciding how to scope the Final Build given limited time before the deadline | I made the final decision myself to simplify to a single pretrained model instead of the two-stage pipeline, after weighing the trade-off Claude explained (simpler/reproducible vs. the original two-stage design) |
| 7 | Help writing a notebook script that loads a pretrained YOLOv8 model and runs it on real parking-lot images | I ran the notebook myself end to end, checked every output image and detection count, and wrote the honest analysis of where it worked and where it failed |
| 8 | Help finding real, publicly available parking-lot test images to use in the final demo (since the original PKLot image files were not saved in this repo) | I reviewed and chose which images to actually use for the test |
| 9 | Help drafting the updated README sections (What Changed, Challenges, Lessons) | I rewrote these in my own words based on what actually happened in my project, not a generic template |
| 10 | Help structuring the final presentation slides to match the assignment's required slide list | I filled in and adjusted the actual content, numbers, and wording myself |

**What I did directly, without AI assistance:**
- Set up and managed the GitHub repository and all commits.
- Ran the entire Blueprint-phase Google Colab notebook: downloaded the PKLot dataset, installed YOLOv8, launched and monitored training.
- Personally verified every result reported in this project (training metrics, test-set validation, vehicle-type detection experiments).
- Made all final technical and scope decisions (Tier selection, what counts as core vs. bonus scope, the decision to simplify the pipeline for the Final Build).
- Recorded the final demo video narrating my own system in my own words.
