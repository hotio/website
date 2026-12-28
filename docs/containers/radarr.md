---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag32276" onclick="CopyToClipboard('tag32276');return false;" class="tag-decoration">nightly</div><div id="tag19066" onclick="CopyToClipboard('tag19066');return false;" class="tag-decoration">nightly-e76c4fe</div><div id="tag26238" onclick="CopyToClipboard('tag26238');return false;" class="tag-decoration">nightly-7.2.0.11154</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/e76c4fe24ddd0f86551822530056e627c1817aed" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52176790186" target="_blank">2026-12-27 21:50:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag5210" onclick="CopyToClipboard('tag5210');return false;" class="tag-decoration">release</div><div id="tag27086" onclick="CopyToClipboard('tag27086');return false;" class="tag-decoration">release-81eaf9a</div><div id="tag29646" onclick="CopyToClipboard('tag29646');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/81eaf9a41f86a70b35d0a2a70c4606cdcaa4f0fc" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52176790406" target="_blank">2026-12-27 21:50:49</a></td></tr>
<tr><td><div id="tag19786" onclick="CopyToClipboard('tag19786');return false;" class="tag-decoration">testing</div><div id="tag19664" onclick="CopyToClipboard('tag19664');return false;" class="tag-decoration">testing-9fc6bfe</div><div id="tag27785" onclick="CopyToClipboard('tag27785');return false;" class="tag-decoration">testing-7.2.0.11156</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/9fc6bfed1c14eb9f8cf9089748f3184ff7a101a2" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52205689066" target="_blank">2026-12-28 01:55:40</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
