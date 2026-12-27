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
<tr><td><div id="tag27061" onclick="CopyToClipboard('tag27061');return false;" class="tag-decoration">nightly</div><div id="tag6522" onclick="CopyToClipboard('tag6522');return false;" class="tag-decoration">nightly-e76c4fe</div><div id="tag3836" onclick="CopyToClipboard('tag3836');return false;" class="tag-decoration">nightly-7.2.0.11154</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/e76c4fe24ddd0f86551822530056e627c1817aed" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52176790186" target="_blank">2026-12-27 21:50:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25168" onclick="CopyToClipboard('tag25168');return false;" class="tag-decoration">release</div><div id="tag9885" onclick="CopyToClipboard('tag9885');return false;" class="tag-decoration">release-81eaf9a</div><div id="tag31060" onclick="CopyToClipboard('tag31060');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/81eaf9a41f86a70b35d0a2a70c4606cdcaa4f0fc" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52176790406" target="_blank">2026-12-27 21:50:49</a></td></tr>
<tr><td><div id="tag23171" onclick="CopyToClipboard('tag23171');return false;" class="tag-decoration">testing</div><div id="tag31800" onclick="CopyToClipboard('tag31800');return false;" class="tag-decoration">testing-b146998</div><div id="tag7351" onclick="CopyToClipboard('tag7351');return false;" class="tag-decoration">testing-7.1.2.11103</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/b1469988efcba869eb5e3c4cb0b0b508bc2d543f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51906410785" target="_blank">2026-12-26 06:01:15</a></td></tr>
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
