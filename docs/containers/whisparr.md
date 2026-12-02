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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag3754" onclick="CopyToClipboard('tag3754');return false;" class="tag-decoration">v2</div><div id="tag11017" onclick="CopyToClipboard('tag11017');return false;" class="tag-decoration">v2-b7bb03d</div><div id="tag20445" onclick="CopyToClipboard('tag20445');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag28511" onclick="CopyToClipboard('tag28511');return false;" class="tag-decoration">v2-v2</div><div id="tag29624" onclick="CopyToClipboard('tag29624');return false;" class="tag-decoration">v2-v2.3</div><div id="tag17585" onclick="CopyToClipboard('tag17585');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/b7bb03db4649267de6c2d399ca8957f248d00161" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097445406" target="_blank">2026-11-28 02:18:49</a></td></tr>
<tr><td><div id="tag27686" onclick="CopyToClipboard('tag27686');return false;" class="tag-decoration">v2-develop</div><div id="tag16416" onclick="CopyToClipboard('tag16416');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag10057" onclick="CopyToClipboard('tag10057');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag30721" onclick="CopyToClipboard('tag30721');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag11633" onclick="CopyToClipboard('tag11633');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag5113" onclick="CopyToClipboard('tag5113');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag3546" onclick="CopyToClipboard('tag3546');return false;" class="tag-decoration">v3</div><div id="tag10950" onclick="CopyToClipboard('tag10950');return false;" class="tag-decoration">v3-19de71a</div><div id="tag26180" onclick="CopyToClipboard('tag26180');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag31408" onclick="CopyToClipboard('tag31408');return false;" class="tag-decoration">v3-v3</div><div id="tag25082" onclick="CopyToClipboard('tag25082');return false;" class="tag-decoration">v3-v3.6</div><div id="tag22949" onclick="CopyToClipboard('tag22949');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/19de71a9c0507e3d7a1c2093aa31b688063b7a32" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097452335" target="_blank">2026-11-28 02:18:53</a></td></tr>
<tr><td><div id="tag15776" onclick="CopyToClipboard('tag15776');return false;" class="tag-decoration">v3-develop</div><div id="tag30040" onclick="CopyToClipboard('tag30040');return false;" class="tag-decoration">v3-develop-3a1007f</div><div id="tag10194" onclick="CopyToClipboard('tag10194');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag8488" onclick="CopyToClipboard('tag8488');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag6749" onclick="CopyToClipboard('tag6749');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag20335" onclick="CopyToClipboard('tag20335');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/3a1007f3461a2b63b0b97bec6f488d8b058a829f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46097448317" target="_blank">2026-11-28 02:18:51</a></td></tr>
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
