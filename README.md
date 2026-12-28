# Elevator Project Poster

Build a project case poster from photos and lift specifications, save the editable project and export a PNG.

电梯项目案例海报与技术文档提取

[**Open live demo**](https://manual-seven-omega.vercel.app/) · [Sample input](docs/project.json) · [Sample output](docs/updated.json) · [MIT](LICENSE)

![Animated walkthrough of the Elevator Project Poster example](docs/workflow.gif)

## When to use it

Prepare case studies for distributor presentations or social posts. The `/extractor` route also handles manuals. For that workflow alone, use [manual-installation](https://github.com/nafucode/manual-installation). The hosted build also shows a Factory Visit link that is absent from this branch.

## Try the example

1. Download [project.json](docs/project.json) using GitHub’s **Download raw file** button. The sample uses fictional data.
2. Load the project JSON, change the description to “Two passenger lifts serve five floors.” and save the project. Compare it with the updated JSON. Add your own authorized photos before exporting a PNG.
3. Compare with [updated.json](docs/updated.json).

## Run locally

Use Node.js 22 with Git. These commands assume macOS or Linux.

```bash
git clone https://github.com/nafucode/poster.git
cd poster
npm install
npm run dev
```

Open [localhost](http://localhost:5173/), or use the address printed by the development server.

Use `/extractor` to review numbered DOCX chapters. Use the home page for the poster editor.

## Data and privacy

The editor stores drafts in local storage. Saved JSON can embed images. Review the file before sharing. The share action may open another app. Automatic translation in the extractor sends text to MyMemory.

## Proposed roadmap

- [ ] Check overflow for long project names
- [ ] Offer a smaller export for messaging apps.

## Contributing

[Open an issue](https://github.com/nafucode/poster/issues) with steps to reproduce, expected behavior and actual results. Use synthetic data only. Check the editor and the exported PNG at full size. Use an invented project and photos you can redistribute. Submit a focused pull request with your test results.

## License

[MIT](LICENSE) © 2026 nafucode. Retain the copyright and license notice in copies or substantial portions. Third-party dependencies and assets retain their own terms. This license grants no trademark rights.
