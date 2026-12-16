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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6734" onclick="CopyToClipboard('tag6734');return false;" class="tag-decoration">v2</div><div id="tag8700" onclick="CopyToClipboard('tag8700');return false;" class="tag-decoration">v2-791ade3</div><div id="tag7837" onclick="CopyToClipboard('tag7837');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag5926" onclick="CopyToClipboard('tag5926');return false;" class="tag-decoration">v2-v2</div><div id="tag20131" onclick="CopyToClipboard('tag20131');return false;" class="tag-decoration">v2-v2.3</div><div id="tag8917" onclick="CopyToClipboard('tag8917');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/791ade35a8660348d4bdf811a06b431e9a053368" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888854543" target="_blank">2026-12-16 19:47:55</a></td></tr>
<tr><td><div id="tag1825" onclick="CopyToClipboard('tag1825');return false;" class="tag-decoration">v2-develop</div><div id="tag1485" onclick="CopyToClipboard('tag1485');return false;" class="tag-decoration">v2-develop-e70ac75</div><div id="tag31998" onclick="CopyToClipboard('tag31998');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag21421" onclick="CopyToClipboard('tag21421');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag3015" onclick="CopyToClipboard('tag3015');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag17791" onclick="CopyToClipboard('tag17791');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e70ac7506cedaf86e5a4996fc6b22c22554b932e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888862204" target="_blank">2026-12-16 19:47:57</a></td></tr>
<tr><td><div id="tag9066" onclick="CopyToClipboard('tag9066');return false;" class="tag-decoration">v3</div><div id="tag2535" onclick="CopyToClipboard('tag2535');return false;" class="tag-decoration">v3-b3e0551</div><div id="tag10150" onclick="CopyToClipboard('tag10150');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag7973" onclick="CopyToClipboard('tag7973');return false;" class="tag-decoration">v3-v3</div><div id="tag7158" onclick="CopyToClipboard('tag7158');return false;" class="tag-decoration">v3-v3.6</div><div id="tag16776" onclick="CopyToClipboard('tag16776');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/b3e05513f6e7dd133ff9398a5c1907243da25abe" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888851145" target="_blank">2026-12-16 19:47:54</a></td></tr>
<tr><td><div id="tag16057" onclick="CopyToClipboard('tag16057');return false;" class="tag-decoration">v3-develop</div><div id="tag32511" onclick="CopyToClipboard('tag32511');return false;" class="tag-decoration">v3-develop-1df4503</div><div id="tag27470" onclick="CopyToClipboard('tag27470');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag26194" onclick="CopyToClipboard('tag26194');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag6993" onclick="CopyToClipboard('tag6993');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag29224" onclick="CopyToClipboard('tag29224');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/1df45034ccf68df157b360e0e2dc896b0fb62038" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451026383" target="_blank">2026-12-15 02:57:10</a></td></tr>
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
