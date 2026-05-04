Nature of the chat client:
Tool-augmented conversational agent running on gpt-4o-mini.

The services that it provides:
Retrieves random facts using tool 'get_random_facts' that retrieves random facts from an external API. When the model determines that a tool is needed to fulfill a request (e.g., “Tell me 3 useless facts”), it generates a structured tool call.

Decisions that I made related to the implementation:
The external API occasionally returns duplicate facts. To address this, an additional line of code was added to remove duplicate facts before formatting the output.
