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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag891" onclick="CopyToClipboard('tag891');return false;" class="tag-decoration">v2</div><div id="tag6472" onclick="CopyToClipboard('tag6472');return false;" class="tag-decoration">v2-63dfe5b</div><div id="tag25312" onclick="CopyToClipboard('tag25312');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag3735" onclick="CopyToClipboard('tag3735');return false;" class="tag-decoration">v2-v2</div><div id="tag32037" onclick="CopyToClipboard('tag32037');return false;" class="tag-decoration">v2-v2.3</div><div id="tag9282" onclick="CopyToClipboard('tag9282');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/63dfe5b72f4b02baa594a19aee784a3083405fac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814775551" target="_blank">2026-12-02 05:07:22</a></td></tr>
<tr><td><div id="tag6845" onclick="CopyToClipboard('tag6845');return false;" class="tag-decoration">v2-develop</div><div id="tag5901" onclick="CopyToClipboard('tag5901');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag29352" onclick="CopyToClipboard('tag29352');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag11990" onclick="CopyToClipboard('tag11990');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag11014" onclick="CopyToClipboard('tag11014');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag28090" onclick="CopyToClipboard('tag28090');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag25824" onclick="CopyToClipboard('tag25824');return false;" class="tag-decoration">v3</div><div id="tag32048" onclick="CopyToClipboard('tag32048');return false;" class="tag-decoration">v3-4efa2a0</div><div id="tag28807" onclick="CopyToClipboard('tag28807');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag12015" onclick="CopyToClipboard('tag12015');return false;" class="tag-decoration">v3-v3</div><div id="tag14565" onclick="CopyToClipboard('tag14565');return false;" class="tag-decoration">v3-v3.6</div><div id="tag4892" onclick="CopyToClipboard('tag4892');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/4efa2a08c051d50660b605d8f43587536c4da7e8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814768567" target="_blank">2026-12-02 05:07:18</a></td></tr>
<tr><td><div id="tag25046" onclick="CopyToClipboard('tag25046');return false;" class="tag-decoration">v3-develop</div><div id="tag23604" onclick="CopyToClipboard('tag23604');return false;" class="tag-decoration">v3-develop-3a1007f</div><div id="tag8538" onclick="CopyToClipboard('tag8538');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag27616" onclick="CopyToClipboard('tag27616');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag11574" onclick="CopyToClipboard('tag11574');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag18804" onclick="CopyToClipboard('tag18804');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/3a1007f3461a2b63b0b97bec6f488d8b058a829f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097448317" target="_blank">2026-11-28 02:18:51</a></td></tr>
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
