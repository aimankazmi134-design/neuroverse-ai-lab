# NeuroVerse AI Lab

**Watch an AI think, then ask it why.**

NeuroVerse is an interactive, browser-based Artificial Intelligence laboratory built as a single-page web application. It brings core AI concepts to life through visual demonstrations, hands-on experiments, algorithm implementations, and explainable results.

## Highlights

- **Intelligent agents:** Explore a vacuum-world agent, its PEAS description, and environment properties.
- **Logic and probability:** Generate truth tables, experiment with Bayes' theorem, and visualize gradient descent on a 3D loss surface.
- **Knowledge representation:** Use a rule-based computer troubleshooter with forward and backward chaining.
- **Search algorithms:** Visualize A*, breadth-first search, depth-first search, uniform-cost search, and greedy best-first search in an interactive 3D maze.
- **Optimization:** Compare a genetic algorithm and simulated annealing on a travelling-salesperson-style delivery tour.
- **Machine learning:** Try a Naive Bayes chatbot and interactive K-means clustering.
- **Interactive AI labs:** Play tic-tac-toe against a minimax agent and train a small neural network on selectable datasets.
- **Experiments and evaluation:** Benchmark search algorithms, examine alpha-beta pruning, and compare neural-network sizes.
- **Practical application:** Plan routes between selected cities in Pakistan using A* and illustrative road-distance estimates.
- **Learning support:** Review architecture notes, A* pseudocode, viva questions, limitations, and future-work ideas.

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API for interactive visualizations and 3D-style rendering

The project is designed to run without a frontend framework or AI service API. Its demonstrations and small AI engines execute in the browser.

## Run Locally

1. Clone or download this repository.
2. Open `index.html` directly in a modern web browser.

No package installation or build step is required. An internet connection may be needed to load the Google Fonts used by the page; the core application is contained in the HTML file.

## Project Structure

```text
neuroverse-ai-lab/
├── index.html   # Complete interactive AI lab (HTML, CSS and JavaScript)
└── README.md    # Project overview and usage guide
```

## Notes and Limitations

- The Pakistan route planner uses illustrative distance estimates, not live traffic or map data.
- The expert system and Naive Bayes chatbot use deliberately limited, educational knowledge bases.
- Benchmark timings and neural-network results depend on the device and browser running the experiments.
- The page includes a student-details placeholder in its footer script; update the `STUDENT` object in `index.html` if you want to display your own details.

## Educational Purpose

NeuroVerse is intended for learning, demonstration, experimentation, and Artificial Intelligence course presentations. It is not a production decision-making system.

## License

No license has been specified yet. Add a `LICENSE` file if you want to grant explicit reuse and distribution permissions.

---

**NeuroVerse AI Lab** · Explore intelligence. Visualize algorithms. Understand the reasoning.