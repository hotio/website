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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17216" onclick="CopyToClipboard('tag17216');return false;" class="tag-decoration">v2</div><div id="tag26771" onclick="CopyToClipboard('tag26771');return false;" class="tag-decoration">v2-271bd57</div><div id="tag11264" onclick="CopyToClipboard('tag11264');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag16588" onclick="CopyToClipboard('tag16588');return false;" class="tag-decoration">v2-v2</div><div id="tag29067" onclick="CopyToClipboard('tag29067');return false;" class="tag-decoration">v2-v2.3</div><div id="tag11335" onclick="CopyToClipboard('tag11335');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag20493" onclick="CopyToClipboard('tag20493');return false;" class="tag-decoration">v2-develop</div><div id="tag8836" onclick="CopyToClipboard('tag8836');return false;" class="tag-decoration">v2-develop-fb31e24</div><div id="tag14511" onclick="CopyToClipboard('tag14511');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag7489" onclick="CopyToClipboard('tag7489');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag24714" onclick="CopyToClipboard('tag24714');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag14465" onclick="CopyToClipboard('tag14465');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/fb31e24d76cb9c82348d971e89fb9c0ed94e75e4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356343102" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag15292" onclick="CopyToClipboard('tag15292');return false;" class="tag-decoration">v3</div><div id="tag11205" onclick="CopyToClipboard('tag11205');return false;" class="tag-decoration">v3-d516d49</div><div id="tag7686" onclick="CopyToClipboard('tag7686');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag22478" onclick="CopyToClipboard('tag22478');return false;" class="tag-decoration">v3-v3</div><div id="tag12374" onclick="CopyToClipboard('tag12374');return false;" class="tag-decoration">v3-v3.6</div><div id="tag22215" onclick="CopyToClipboard('tag22215');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/d516d49cc2f36e29688f2c5059112987c563f9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974267093" target="_blank">2026-12-22 04:41:47</a></td></tr>
<tr><td><div id="tag21524" onclick="CopyToClipboard('tag21524');return false;" class="tag-decoration">v3-develop</div><div id="tag30706" onclick="CopyToClipboard('tag30706');return false;" class="tag-decoration">v3-develop-e229059</div><div id="tag30377" onclick="CopyToClipboard('tag30377');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag2617" onclick="CopyToClipboard('tag2617');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag20934" onclick="CopyToClipboard('tag20934');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag12004" onclick="CopyToClipboard('tag12004');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e22905943fa0270ac96c87dde03cbf23fc7d8a41" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356336955" target="_blank">2026-12-23 14:29:08</a></td></tr>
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
