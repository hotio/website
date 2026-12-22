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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32620" onclick="CopyToClipboard('tag32620');return false;" class="tag-decoration">v2</div><div id="tag15677" onclick="CopyToClipboard('tag15677');return false;" class="tag-decoration">v2-271bd57</div><div id="tag23211" onclick="CopyToClipboard('tag23211');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag21645" onclick="CopyToClipboard('tag21645');return false;" class="tag-decoration">v2-v2</div><div id="tag14246" onclick="CopyToClipboard('tag14246');return false;" class="tag-decoration">v2-v2.3</div><div id="tag24865" onclick="CopyToClipboard('tag24865');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag25743" onclick="CopyToClipboard('tag25743');return false;" class="tag-decoration">v2-develop</div><div id="tag16714" onclick="CopyToClipboard('tag16714');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag2587" onclick="CopyToClipboard('tag2587');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag14599" onclick="CopyToClipboard('tag14599');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag195" onclick="CopyToClipboard('tag195');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag10155" onclick="CopyToClipboard('tag10155');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag29614" onclick="CopyToClipboard('tag29614');return false;" class="tag-decoration">v3</div><div id="tag16516" onclick="CopyToClipboard('tag16516');return false;" class="tag-decoration">v3-dea4031</div><div id="tag4108" onclick="CopyToClipboard('tag4108');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag1797" onclick="CopyToClipboard('tag1797');return false;" class="tag-decoration">v3-v3</div><div id="tag28568" onclick="CopyToClipboard('tag28568');return false;" class="tag-decoration">v3-v3.6</div><div id="tag13037" onclick="CopyToClipboard('tag13037');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/dea4031d8d451d9364dbf075cef2754e13f1a798" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380192480" target="_blank">2026-12-18 20:18:09</a></td></tr>
<tr><td><div id="tag30000" onclick="CopyToClipboard('tag30000');return false;" class="tag-decoration">v3-develop</div><div id="tag17031" onclick="CopyToClipboard('tag17031');return false;" class="tag-decoration">v3-develop-c652dc2</div><div id="tag13254" onclick="CopyToClipboard('tag13254');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag13495" onclick="CopyToClipboard('tag13495');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag15104" onclick="CopyToClipboard('tag15104');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag23990" onclick="CopyToClipboard('tag23990');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c652dc26f0af6efa5af5a607773b60435ec0bde1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380204014" target="_blank">2026-12-18 20:18:13</a></td></tr>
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
