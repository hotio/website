---
hide:
  - toc
title: hotio/bazarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/bazarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/bazarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/morpheus65535/bazarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag6389" onclick="CopyToClipboard('tag6389');return false;" class="tag-decoration">nightly</div><div id="tag19990" onclick="CopyToClipboard('tag19990');return false;" class="tag-decoration">nightly-63baa28</div><div id="tag20717" onclick="CopyToClipboard('tag20717');return false;" class="tag-decoration">nightly-1.6.3-beta.45</div><div id="tag29823" onclick="CopyToClipboard('tag29823');return false;" class="tag-decoration">nightly-v1</div><div id="tag21908" onclick="CopyToClipboard('tag21908');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag3461" onclick="CopyToClipboard('tag3461');return false;" class="tag-decoration">nightly-v1.6.3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/63baa281ac7f5de163603cedcf45ec432ebe9d6b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/46788332859" target="_blank">2026-12-02 01:34:40</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30950" onclick="CopyToClipboard('tag30950');return false;" class="tag-decoration">release</div><div id="tag1265" onclick="CopyToClipboard('tag1265');return false;" class="tag-decoration">release-3a17606</div><div id="tag11906" onclick="CopyToClipboard('tag11906');return false;" class="tag-decoration">release-1.6.2</div><div id="tag16049" onclick="CopyToClipboard('tag16049');return false;" class="tag-decoration">release-v1</div><div id="tag26938" onclick="CopyToClipboard('tag26938');return false;" class="tag-decoration">release-v1.6</div><div id="tag32261" onclick="CopyToClipboard('tag32261');return false;" class="tag-decoration">release-v1.6.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/3a176063292c14024662468f2f33b4993bc06704" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/46999680023" target="_blank">2026-12-03 00:00:45</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="bazarr" \
        -p 6767:6767 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6767/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/bazarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      bazarr:
        container_name: bazarr
        image: ghcr.io/hotio/bazarr
        ports:
          - "6767:6767"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6767/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
