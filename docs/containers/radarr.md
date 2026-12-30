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
<tr><td><div id="tag17679" onclick="CopyToClipboard('tag17679');return false;" class="tag-decoration">nightly</div><div id="tag22595" onclick="CopyToClipboard('tag22595');return false;" class="tag-decoration">nightly-02d0efa</div><div id="tag8393" onclick="CopyToClipboard('tag8393');return false;" class="tag-decoration">nightly-7.2.1.11161</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/02d0efa288acfb14b2933aa57a75157589dcb88c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52854803795" target="_blank">2026-12-30 22:39:15</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2975" onclick="CopyToClipboard('tag2975');return false;" class="tag-decoration">release</div><div id="tag25931" onclick="CopyToClipboard('tag25931');return false;" class="tag-decoration">release-115c3bc</div><div id="tag21516" onclick="CopyToClipboard('tag21516');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/115c3bcc101b4d6caf16546c2d7d5447de5b487a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52716287695" target="_blank">2026-12-30 08:56:50</a></td></tr>
<tr><td><div id="tag18478" onclick="CopyToClipboard('tag18478');return false;" class="tag-decoration">testing</div><div id="tag28917" onclick="CopyToClipboard('tag28917');return false;" class="tag-decoration">testing-7390e09</div><div id="tag7996" onclick="CopyToClipboard('tag7996');return false;" class="tag-decoration">testing-7.2.0.11156</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/7390e098cccb20e6344cf88d34cbd1754e67b9fe" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52716279327" target="_blank">2026-12-30 08:56:46</a></td></tr>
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
