---
hide:
  - toc
title: hotio/slskd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/slskd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/slskd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project (GNU AGPL-3.0 license)](https://github.com/slskd/slskd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag3312" onclick="CopyToClipboard('tag3312');return false;" class="tag-decoration">nightly</div><div id="tag24457" onclick="CopyToClipboard('tag24457');return false;" class="tag-decoration">nightly-67ad910</div><div id="tag4276" onclick="CopyToClipboard('tag4276');return false;" class="tag-decoration">nightly-0.26.2.65534-8ae1a1af</div></td><td>Canary releases</td><td><a href="https://github.com/hotio/slskd/commit/67ad910c72182bab4a6bf2be0b656148dda4d60a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/49957096109" target="_blank">2026-12-17 02:11:06</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16440" onclick="CopyToClipboard('tag16440');return false;" class="tag-decoration">release</div><div id="tag17954" onclick="CopyToClipboard('tag17954');return false;" class="tag-decoration">release-08d0571</div><div id="tag11396" onclick="CopyToClipboard('tag11396');return false;" class="tag-decoration">release-0.26.2</div><div id="tag12257" onclick="CopyToClipboard('tag12257');return false;" class="tag-decoration">release-v0</div><div id="tag26427" onclick="CopyToClipboard('tag26427');return false;" class="tag-decoration">release-v0.26</div><div id="tag14273" onclick="CopyToClipboard('tag14273');return false;" class="tag-decoration">release-v0.26.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/slskd/commit/08d0571a43fc273d7e605b9984f84656ff918385" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/slskd/actions/runs/49911210753" target="_blank">2026-12-16 21:38:07</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="slskd" \
        -p 5030:5030 \
        -p 5031:5031 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5030/tcp,5031/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/slskd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      slskd:
        container_name: slskd
        image: ghcr.io/hotio/slskd
        ports:
          - "5030:5030"
          - "5031:5031"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5030/tcp,5031/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
