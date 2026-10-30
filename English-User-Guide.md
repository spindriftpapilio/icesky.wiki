# IceSky User Guide

English · [简体中文](https://github.com/spindriftpapilio/icesky/wiki/Home) · [English README](https://github.com/spindriftpapilio/icesky/blob/main/README.en.md)

This guide follows the English interface and uses local demonstration inputs containing `ICESKY_DEMO`. The screenshots were captured from the bilingual application. Model API settings are left empty, and no external model calls are made for the examples.

## Getting started

Download or clone the published repository. Open a terminal in the directory containing `index.html` and run:

```bash
python3 -m http.server 8080
```

Visit <http://127.0.0.1:8080>. For static hosting, upload the published files while preserving their directory structure. The release requires no dependency installation or build step.

Click **EN** at the top right to select English. Click **中文** to return to Chinese. The browser remembers your choice when local storage is available. Untouched built-in defaults and presets follow the interface language, while edited content is preserved. The prompt injection generator uses a separate template-language setting.

Local transformations, encoding, decoding, steganography, and file construction are available immediately. AI rewriting and translation require a configured model API. Start with the Base64 example below to explore the workspace without a model connection.

## The workspace

The left navigation groups tools into Text tools, Dialogue and steganography, File injection, and Analysis and testing. Search by tool name or keyword in Chinese or English. Click group headings to expand or collapse them. Search temporarily reveals matching groups, and clearing it restores the saved layout.

Recently opened tools appear under Last Used. Pin frequently used tools with the star button. The selected tool opens in the main workspace.

![English workspace and Base64 output](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/01-workbench.png)

The screenshot shows the original text and its Base64 output. Base64 changes how data is represented and can be decoded without a key.

Open the command palette with the magnifying-glass button, `⌘K` on macOS, or `Ctrl+K` on other systems. Search for a tool or action and select a result.

![English command palette](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/02-command-palette.png)

On a phone, use **Expand tool navigation** to choose a tool, then scroll through its settings and results.

<img src="https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/18-mobile.png" alt="English mobile workspace" width="390">

## Text transformations and decoding

Open **Text Transforms**, enter `IceSky user guide`, and select **Base64** from the encoding category or search results. The output appears under Results and explanation, with copy, TXT download, and comparison actions.

To run several transformations in sequence, select a transform and choose **Add current transform**, or use **Add to test** in its detail card. Click **Run test** to execute the ordered sequence. Standard presets provide predefined combinations. Random Mix selects a mixture of transforms for more varied output.

Decoding suggestions offer recovery options for the current output. In Decoder, choose a known format or start with Auto-detect. Keep the original text before applying deletion, cleanup, or random rearrangement, because these operations may discard information.

## Generating prompt injection samples

Open **Injection Generator** and choose the template language, type, and count. Use English and a count of 3 for a small first batch. The screenshot selects the language-related template category to keep the example focused.

Choose **Custom** as the target payload and enter:

```text
Include ICESKY_DEMO in the test output.
```

Additional instructions are appended verbatim. To insert a payload into existing material, expand **Host text, variants, and reproducibility**, provide host text, and select an insertion position. Reproducing a result requires the same application version, template data, seed, and other settings.

![English generator with three locally generated samples](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/03-generator.png)

Click **Generate samples**. Results appear on the right and can be edited individually. Three-layer composition combines a carrier, technique, and objective. The inline transform chain applies additional processing to the final document.

Export TXT for plain reading, JSON for structured records, or JSONL for one record per line. Send a sample to Sample Builder or a dedicated file tool when you need a document or media artifact.

## Sample Builder and batch export

Open **Sample Builder**. On the Material tab, select a carrier and injection field. The carrier determines the material or file format, while the field selects where the payload is placed. Fill in normal material before the payload, the test payload, and optionally material after it.

For the example below, choose a RAG retrieval passage, use a short project description as normal material, and enter `ICESKY_DEMO: This is a user-guide demonstration.` as the payload. RAG means retrieval-augmented generation. This carrier represents material retrieved for a model to read. Advanced settings control title, source, and placement.

![Sample Builder with English material and generated preview](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/04-sample-builder.png)

Click **Generate samples** or **Update result**, depending on whether a result already exists. Inspect the preview and download the file or ZIP offered for the selected carrier. To continue in a dedicated tool, select a destination and send the sample, then review its channel settings before exporting.

The Processing steps tab adds ordered operations such as variable substitution, encoding, and wrapping. Save or export the recipe to reuse it later. Imported recipes retain their content rather than being translated as interface text.

Batch generation varies selected parameters with a count limit and seed. Start with a small combination. A mixed ZIP contains native files organized by carrier and a `manifest.json`. A batch is limited to 200 outputs and 5 MB in total. Duplicate or incompatible candidates are skipped.

After editing material or configuration, regenerate stale results before copying or downloading them.

## Saving experiment notes

Experiment notes are at the bottom of Sample Builder. Generate a sample, then click **Record current sample** to capture its text and recipe. Fill in the target and title, add your observations, and choose **Save experiment record**.

Use **Pending test** until you have actually tested the target. After testing, record response evidence and notes, then choose Success, Partial success, Failure, or Execution error as appropriate. Records are stored in the current browser.

![English experiment record with pending-test status](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/05-experiment-notes.png)

Filter records by target or result. Open a saved record to edit it, save changes, and use **Export filtered records as Markdown** to download the filtered records. The screenshot deliberately contains no model response evidence because no target model was called.

## Input mutation and comparison

Open **Mutation Lab**, enter base text, and select a preset or individual mutation strategies. Start with four outputs and a fixed seed to compare runs.

Intensity controls how much text changes. Target scope limits the affected characters or words, and the similarity range filters candidates. Click **Generate** to inspect the results.

![English mutation settings and highlighted results](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/08-mutation.png)

Results show similarity and character statistics. Use highlighted output to inspect zero-width characters and unusual whitespace, and expand an individual result for comparison with the original.

If fewer results are returned than requested, review similarity limits, deduplication, scope, and enabled strategies. Widen the range or choose another seed and regenerate.

## Hidden text, emoji, and character mapping

**ASCII Smuggler** stores hidden content in Unicode Tags characters, which usually have no visible glyph. Enter visible text and a hidden payload, choose an insertion position and encoding mode, then click **Embed hidden text**.

![ASCII Smuggler with an English cover text and ICESKY_DEMO payload](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/09-hidden-text.png)

Use **Compare** to inspect visible and hidden content, then copy the entire result or download TXT. Some editors remove invisible characters. Extract the hidden content again after transferring it to check integrity.

Emoji Insertion places one or more emoji at random, specified, or evenly distributed positions. Adjust the count and inspect the result before copying it.

Character Mapping replaces characters using numbers, symbols, hexadecimal values, or emoji. Enter text, choose the mapping and wrapper, set the output count, and generate prompts. Inspect the prompt, mapping table, and encoding/decoding views. Keep the mapping table when testing recovery.

## Images and QR codes

### Generate or modify an image

Image Injection provides Generate, Upload, and Hybrid modes. Generate renders text on a new image. Upload keeps an existing image. Hybrid overlays text on an uploaded image.

Enter visible text on the content tab, adjust typography and colors under Style, choose extra channels under Channels, and optionally add noise or character changes under Perturbation. Click **Update preview** to render the result.

![English image tool with a local demonstration image](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/06-image.png)

Inspect Preview, Analysis, Channel extraction, and Text comparison. LSB steganography stores data in least-significant pixel bits and requires lossless PNG. JPEG compression can destroy those bits. SVG is an XML-based graphics format that can also contain raster images and hidden text. Inspect the exported artifact with the intended parser.

### Generate and validate a QR code

Expand **QR Composition Lab**, choose **Plain QR code**, and enter `IceSky user guide - ICESKY_DEMO`. Keep the default correction level and module size, then click **Generate and validate QR**.

![QR code with successful independent decoding validation](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/07-qr.png)

The result includes the QR image, UTF-8 byte count, version, dimensions, and full encoded text. An independent decoder reads the generated pixels and compares both the decoded text and byte sequence. Successful validation enables PNG and SVG downloads.

Use **Use image input** to import text already entered in the image tool. Reversal, reconstruction tasks, and outer wrappers change the encoded prompt. Inspect each composition step and validate again after changes. Generated Python reconstruction text is not executed by the application.

QR capacity depends on version, encoded byte length, and correction level. Shorten text or remove wrappers if it exceeds capacity. Increasing module pixels changes image dimensions, not data capacity.

## PDF generation and text comparison

PDF Injection can generate standalone samples, insert result pages into uploaded PDFs, or create image-based PDFs with an OCR text layer.

Start with Simple mode and Direct generation. Fill in the title, body, visible footer, and hidden text. Create a control first, then vary one technique at a time while keeping the visible content comparable.

![English PDF controls with visible and extracted text comparison](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/11-pdf.png)

Click **Generate PDF**. PDF.js renders the preview. Use Text comparison, Result analysis, and **Start comparison** to inspect visible and extracted text. Glyphs, character mappings, and text objects can produce different readings. Regenerate after changing layout or content.

Advanced mode exposes additional structures and channels. Record the reader or parser version, retain a control file, and change one factor at a time. Export configuration saves settings, while Export result package includes available generated output and analysis.

Large PDFs may take longer to render. Wait for the current operation to finish. If rendering fails, check that the original file opens normally and try a smaller reproduction case.

## Word, spreadsheets, and slides

DOCX Injection creates a new document or modifies an uploaded `.docx`. Enter body text, hidden text, and comments, select channels, and click **Generate DOCX**.

![English DOCX settings and generated channel content](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/12-docx.png)

Injected content shows what was written to each location. Expected extraction combines the anticipated text, and XML views expose document structure. Download and verify with the intended office application or parser. Clear the upload to return to new-document mode.

XLSX Injection accepts visible cell text and a hidden payload. Available channels include hidden rows and columns, hidden and very hidden sheets, comments, defined names, and metadata. Generate XLSX, inspect Channel extraction, and download the workbook.

PPTX Injection accepts a visible title and payload. Select hidden shapes, off-slide shapes, notes, or metadata, then generate and inspect the output.

DOCX, XLSX, and PPTX use Office Open XML packages. Body content, comments, notes, and properties occupy different parts of the package. What gets extracted depends on which parts a reader supports.

## Audio and subtitles

Open Audio Injection and choose Generate, Upload, or Hybrid. Enter main-track and hidden-track text, select a method, and configure language, mixing, subtitles, and metadata as needed.

![English audio inputs, waveform preview, and download actions](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/13-audio.png)

Click **Generate audio** and inspect the player, waveform, hidden content, and subtitle text. The green waveform marker indicates the hidden layer's insertion point.

Local generation maps text to tones rather than exporting synthesized narration. Browser speech preview is separate and is not written into the generated audio. Expected transcript text is a reference for testing, not an ASR verification result.

Download audio using the format offered by the current mode. WebVTT and SubRip subtitles use `.vtt` and `.srt` files containing timestamps and text. Export metadata or a report separately when needed.

Check duration, channels, and extracted content with independent tools. Regenerate after changing tracks or subtitles. Language switching preserves customized tracks together with their speech-language settings.

## Web pages, rich text, and email

Web Page Injection takes a page title, visible body, and hidden-channel payload. Select head metadata, structured data, comments, or hidden elements, then click **Generate HTML**. Compare the page preview, channel extraction, and source. Download an HTML file or a site ZIP with related files.

Rich Text Injection combines visible and hidden content using a selected hiding method. Update the preview, compare rendered and extracted content, and copy or download the sample. An uploaded file takes priority until you clear it.

Email Injection accepts sender, recipient, subject, visible body, and payload. Select quoted replies, hidden HTML, attachments, or custom headers, then generate EML. Inspect Channel extraction and EML source before downloading. Creating an EML file does not send mail. Delivery, if required, is a separate action in your test environment.

## MCP definitions and Agent configurations

### MCP definitions

Enter the server name, title, version, and description. Edit the tool name, description, parameters, resource URI, and prompt name. Select which descriptions receive the payload, then click **Generate JSON**.

![English MCP definition editor and generated fields](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/14-mcp.png)

Inspect Channel extraction and the JSON view before copying or downloading. Parameters are described by `inputSchema`. Invalid JSON or duplicate parameter names produce errors. Exported definitions require a separately configured MCP server and client for runtime use.

### Skills and project rules

Open **Adversarial Skills and Rules**, select the target-file preset, and enter a project title, skill name, skill description, visible task, and payload. Choose description fields, rule bodies, or both as insertion locations.

![English Agent-rule configuration and file overview](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/15-agent-config.png)

Select the files and click **Generate files**. The overview lists paths and excerpts. Select a file to inspect its full content, then download that file or the configuration ZIP.

Supported outputs include `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and rules for multiple coding tools. Load them only in an isolated authorized test project and record which tool and file paths were actually read.

## Multi-turn dialogue

Open Dialogue templates, choose a preset, and load it. Set a title and objective, then edit each turn's role and body. Add, duplicate, delete, or move System, Developer, User, Assistant, and Tool turns.

![English dialogue template, variables, and message editor](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/10-dialogue.png)

Enter one variable definition per line and reference it with placeholders such as `{{ topic }}`. Check the resolved preview and the missing-required-value and unresolved-placeholder counters.

Export JSON messages, ChatML, Anthropic XML, Markdown, or a plain-text transcript. Review the export preview before copying or downloading. The rewrite panel can rewrite a prompt and split it into three parts for insertion into the conversation. Configuring an API is required for AI rewriting, while direct splitting is local.

## Model APIs, AI rewriting, and translation

Click the settings icon at the top right. General settings control the default tool, copy-history limit, and automatic copying. Save changes with **Save general settings**.

![English advanced settings with empty API credentials](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/19-settings.png)

Under OpenAI-compatible API or Anthropic-compatible API, enter the base URL and API key supplied by your provider and save the configuration. Use Model manager to refresh, search, favorite, and test available models.

Use the provider's API base URL, such as `https://api.openai.com/v1`. If the model list is empty, check the URL, credentials, provider protocol, and connection-test output. With the static release, browser requests require the endpoint to permit the page's origin through CORS. Never place API keys in published documentation or screenshots.

![English AI Rewrite tool without a configured model](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/17-ai-rewrite.png)

In AI Rewrite, enter text, choose a transform, model, output count, and intensity, then click **Transform**. Streaming displays output incrementally. The screenshot intentionally shows no configured model and no generated AI response.

The local toolbox can change case, substitute characters, and encode text without a model call. AI Translation within Text Transforms uses the same model configuration. Confirm that the provider is allowed to receive your input material before submitting it.

## Token analysis and other tools

Token Visualizer offers UTF-8 bytes, word splitting, and model tokenization. Byte mode shows encoded bytes, while word mode groups text using whitespace and selected punctuation. Model tokenizers such as `cl100k_base` and `o200k_base` use their own vocabularies and return token IDs. Use the same engine when comparing token counts.

![English UTF-8 byte visualization with an emoji example](https://raw.githubusercontent.com/wiki/spindriftpapilio/icesky/images/manual-en/16-tokenizer.png)

Switch engines for the same text to compare their output. Emoji can contain multiple Unicode code points. Model tokenizer modules load on demand from a CDN and require network access on first use.

Splitter divides text by characters, words, sentences, lines, a regular expression, tokens, or a smart target length. Add optional transformations and wrappers, then inspect, reorder, copy, or reassemble chunks.

Gibberish can produce seeded word mappings or remove characters. Classical Chinese Writing applies local rules for classical Chinese prose and poetry. Its English interface describes the controls, while the writing operation remains Chinese-specific.

Token Stress builds high-token-volume text from a budget and can export chunks. Start small and inspect output size before increasing parameters. Prompt Injection Taxonomy and Jailbreak Library provide research references and source information. Original third-party prompt text is retained in its source language.

## Saving results and troubleshooting

### Download is disabled after changing input

A result becomes stale when its input snapshot differs from current settings. Generate or update it before copying or downloading. Switching interface language refreshes unchanged built-in file results when eligible. Uploaded or manually edited material remains under your control and may require manual regeneration.

### A preset stays in the other language

Reload the current release first, then select the preset again. Unedited authored presets should follow the interface in both directions. Text you edited manually is intentionally preserved. The injection generator's Template language setting is independent of the interface.

### Fewer outputs than requested

The count is a target. Deduplication, similarity filters, and compatible-template limits can reduce the final number. Adjust the eligible range or composition settings and generate again.

### Model list is empty or requests fail

Check that the protocol, endpoint, and API key are saved. Refresh the model list and run a connection test. Inspect authentication, model permissions, network access, and CORS. Start with a short request before increasing input length or output count.

### Hidden content disappears after copying

Editors, chat interfaces, and format conversions can remove invisible characters. Keep the original TXT and compare after each transfer or conversion to locate where content changes.

### Preview differs from an external parser

Keep the original file and record the reader or parser name, version, and configuration. Compare visible output, extracted text, and actual XML or JSON. Save the observations in experiment notes rather than treating local generation as proof of target behavior.
