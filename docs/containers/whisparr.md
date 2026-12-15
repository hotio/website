---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14635" onclick="CopyToClipboard('tag14635');return false;" class="tag-decoration">v2</div><div id="tag10563" onclick="CopyToClipboard('tag10563');return false;" class="tag-decoration">v2-9954a46</div><div id="tag9998" onclick="CopyToClipboard('tag9998');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag30732" onclick="CopyToClipboard('tag30732');return false;" class="tag-decoration">v2-v2</div><div id="tag13418" onclick="CopyToClipboard('tag13418');return false;" class="tag-decoration">v2-v2.3</div><div id="tag22934" onclick="CopyToClipboard('tag22934');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/9954a460646a3548ea7d019f44a6a20a4005e62f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451016550" target="_blank">2026-12-15 02:57:07</a></td></tr>
<tr><td><div id="tag19599" onclick="CopyToClipboard('tag19599');return false;" class="tag-decoration">v2-develop</div><div id="tag987" onclick="CopyToClipboard('tag987');return false;" class="tag-decoration">v2-develop-43c5f66</div><div id="tag9006" onclick="CopyToClipboard('tag9006');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag11561" onclick="CopyToClipboard('tag11561');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag28539" onclick="CopyToClipboard('tag28539');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag12182" onclick="CopyToClipboard('tag12182');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/43c5f6685c3d29382e20b1a1a543ab053d9dd1d6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451015070" target="_blank">2026-12-15 02:57:06</a></td></tr>
<tr><td><div id="tag28615" onclick="CopyToClipboard('tag28615');return false;" class="tag-decoration">v3</div><div id="tag28859" onclick="CopyToClipboard('tag28859');return false;" class="tag-decoration">v3-f2c14e9</div><div id="tag4061" onclick="CopyToClipboard('tag4061');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag7109" onclick="CopyToClipboard('tag7109');return false;" class="tag-decoration">v3-v3</div><div id="tag19113" onclick="CopyToClipboard('tag19113');return false;" class="tag-decoration">v3-v3.6</div><div id="tag6756" onclick="CopyToClipboard('tag6756');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2c14e9367feabee29537eb4929c58a28f7531d6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868963322" target="_blank">2026-12-11 20:27:16</a></td></tr>
<tr><td><div id="tag21241" onclick="CopyToClipboard('tag21241');return false;" class="tag-decoration">v3-develop</div><div id="tag27518" onclick="CopyToClipboard('tag27518');return false;" class="tag-decoration">v3-develop-1df4503</div><div id="tag22521" onclick="CopyToClipboard('tag22521');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag10369" onclick="CopyToClipboard('tag10369');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag32512" onclick="CopyToClipboard('tag32512');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag22756" onclick="CopyToClipboard('tag22756');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/1df45034ccf68df157b360e0e2dc896b0fb62038" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451026383" target="_blank">2026-12-15 02:57:10</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
