# Correct a record or suggest a meeting source

[Open a GitHub issue](https://github.com/TheCivicAtlas/national-civics-catalog/issues/new/choose) and select **Data correction** or **Source suggestion**. You can contribute without editing any files.

Give the public body's name and location, the record ID if known, the continuing source URL and a public page showing that the body operates or authorizes it. Explain what changed. A calendar, agenda index or recording archive can cover many meetings. A single agenda or video covers only one.

Use public evidence. Leave out credentials, personal information, private research and copies of meeting materials.

## Propose an edit

1. Fork the [GitHub catalog](https://github.com/TheCivicAtlas/national-civics-catalog). Edit only the relevant lines in `states/*.jsonl`. Preserve existing record IDs, order and roster evidence.
2. Follow the [schema](schema.json). For a new source, include its URL, type, platform, access method, relationship to the body, public evidence URL and date checked. Set `meeting_source_status` to `unverified` for review.
3. Open the source and evidence links. Check that the public body, location and meeting collection match, including when an AI assistant helped with the research.
4. Review the changes and open a pull request. Describe the evidence. Maintainers check record structure and review the source before accepting edits.

Discuss large imports, new public bodies or schema changes in an issue first. The catalog accepts source records and documentation. Leave meeting content and application code in their respective projects.

## Contribution terms

By submitting catalog data, schema changes, metadata or documentation, you confirm you have the right to contribute them and agree to release any copyright and related rights you hold in those contributions under [CC0 1.0 Universal](LICENSE). Contributing does not give you ownership or control of the catalog or make you a joint author. Use your own words and identify the source and license of any third-party material you have permission to include.

