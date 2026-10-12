## Lore workspace

Choose an owner on each side of **Lore**: character, channel, world/hub, lorebook, or an existing thread lore owner. Search filters content and keywords; lists show 50 entries per page.

**Server: Server-wide lore** is also available and applies to eligible characters throughout that server. Use **Import JSON entries** under either owner list to preview a SillyTavern or RisuAI file and add entries directly to that owner. The **Direct lore entry import** section in Imports provides the same flow. These imports create independent entries without creating a lorebook, replacing existing entries, or removing entries absent from the file. Identical content/rules/pin state are skipped, including duplicates within one upload. Unsupported imported features stay preserved and inactive. A changed destination requires a fresh preview. Named lorebooks retain their separate synchronization workflow.

Drag an entry by its handle onto the other drop area, including its padding or an empty list. The workspace shows **Saving lore changes…** and waits for that move to finish before accepting another drag. Lists update after the saved change, and the destination opens the page containing the moved entries. Drops within the same owner do not change insertion priority.

Each entry is one compact row with an **Edit entry** (pencil) button and a ⋯ menu holding **Move left/right** and **Delete**. Check individual entries or use **Select page**, then choose **Move selected left/right** or **Delete selected**. Selection can span pages and owners; **Clear selection** resets it. Deletes show a confirmation with the selected count and a preview. Bulk moves and deletes either complete for the entire selection or leave it unchanged if an entry was edited, moved, or removed in another session. After a conflict, both lists reload and selection clears so you can review current data.

The **Edit entry** button also offers Move and Copy. Copies are independent; moves retain their activation identity, rule settings, and source-message provenance. Transfers only work within the selected server. Moving channel lore to a character makes it follow that character; moving character lore into a channel shares it with eligible characters there.

The editor includes enabled, constant, pinned, keyword, and priority fields plus advanced matching, probability, grouping, recursion, timing, character filters, and placement settings. Keyword arrays use JSON so a comma inside a regex is preserved. Within each prompt position, entries are assembled in ascending priority: higher values appear later in the context. Higher priority values also win when the World Info budget is constrained. Priority zero is valid.

Unsupported imported features remain visible and inactive. Use the preserved import-fields editor to remove unavailable dependencies, and choose a supported placement. Export retains effective settings and unknown source fields.

Owner exports retain imported source IDs and include a `llmcord_pinned` field for restoring pin state in llmcord. Reimporting an exported manual entry into the same owner presents a collision decision rather than silently duplicating or overwriting it.

## Imports

The **Import lorebook** button in **Lore** opens **Imports**. Under **Named lorebooks**, enter a lorebook name, choose **Server lorebook** or **Channel lorebook**, and click **Create lorebook**. Expand the lorebook, choose **Upload JSON lorebook for preview**, resolve any conflicts, and click **Apply lorebook sync**. Enable server lorebooks in the desired worlds or hubs; channel lorebooks apply to their bound channel and threads. **Edit entries in Lore** opens the lorebook's entries in the **Lore** workspace.

**Imports** previews V2/V3 JSON/PNG character cards and standalone lorebook JSON. Lorebooks accept entry arrays, SillyTavern `entries` objects/arrays, and RisuAI version-1 exports (`type: risu`, `ver: 1`, `data: [...]`). The preview identifies the format. Select a home world or destination book before uploading. Review changes and resolve every conflict before applying. Previews expire after 15 minutes; a changed owner revision requires another preview.

RisuAI primary/secondary keywords, selective matching, insertion order (including zero), always-active flags, and regex toggles are mapped to runtime rules. **Keyword matching** in the lore editor can explicitly select literal keys, regex patterns, or automatic detection of `/pattern/flags` syntax. Original entry fields, folder references, and unknown metadata are retained. Folder records are inactive metadata; the editor does not recreate RisuAI's folder tree. Other RisuAI modes, `@@` decorators, and content macros beyond `{{char}}`/`{{user}}` are preserved and flagged as inactive until rewritten or remapped. Exports use the existing llmcord/SillyTavern entry structure and retain source fields; this adds import support, not a RisuAI-format exporter.

RisuAI entry IDs are used when present. Exports without IDs use array indices for reimport matching, so keep their entry order stable when syncing into an existing book. The original export wrapper is retained with the book.

Reimports preserve manual additions. An imported entry that was edited, moved, or deleted requires a decision if its source changes. Keeping the current entry does not recreate it in its previous owner. Character text and manually uploaded default avatars also have conflict choices. Moving a character's home world can prune ineligible casts.

For older databases, known embedded-card entries are tracked conservatively. Unmatched legacy lore remains independent, and uncertain card-text changes require a choice.
