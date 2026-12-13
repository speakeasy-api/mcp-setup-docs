# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Excalidraw` in **Search MCP servers...**.
5. Open the **Excalidraw** entry and click **Add**. This opens the **Add to Project** dialog.
6. Under **Identity**, keep **No Identity** selected, and add no **Upstream headers**.
7. Click **Add to Project**.
8. If the dialog shows a **Guardrails** step, finish it or click **Skip for now**.
9. After **Server added successfully**, click **Configure MCP settings** to open the server.

<!-- screenshot: the Excalidraw Add to Project dialog with No Identity selected; no credential values need redaction -->

### Connect your credentials {#connect-speakeasy-credentials}

Excalidraw's hosted server is public, so there is no upstream credential to connect. In the server's **Settings**, the **Identity** section stays on **No Identity**. This is separate from access to your project's Speakeasy MCP Gateway, which still uses the project's normal access controls.

<!-- screenshot-exception: there is no credential form to complete for this open Authentication Option -->

To use the interactive diagram interface, connect through a client that supports [MCP Apps](https://modelcontextprotocol.io/docs/extensions/apps). Interactive rendering in the Speakeasy dashboard or gateway is not verified.

This guide covers setup only. For the hosted URL, client support, and tool behavior, see [Excalidraw's MCP App README](https://github.com/excalidraw/excalidraw-mcp/blob/main/README.md).
