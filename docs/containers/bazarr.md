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
<tr><td><div id="tag10990" onclick="CopyToClipboard('tag10990');return false;" class="tag-decoration">nightly</div><div id="tag10257" onclick="CopyToClipboard('tag10257');return false;" class="tag-decoration">nightly-e9439ea</div><div id="tag32331" onclick="CopyToClipboard('tag32331');return false;" class="tag-decoration">nightly-1.6.3-beta.46</div><div id="tag25006" onclick="CopyToClipboard('tag25006');return false;" class="tag-decoration">nightly-v1</div><div id="tag12766" onclick="CopyToClipboard('tag12766');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag19850" onclick="CopyToClipboard('tag19850');return false;" class="tag-decoration">nightly-v1.6.3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/e9439ea077aa1ff3d08659bef717713a7ab8b9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/46999656880" target="_blank">2026-12-03 00:00:36</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23559" onclick="CopyToClipboard('tag23559');return false;" class="tag-decoration">release</div><div id="tag29349" onclick="CopyToClipboard('tag29349');return false;" class="tag-decoration">release-3a17606</div><div id="tag22178" onclick="CopyToClipboard('tag22178');return false;" class="tag-decoration">release-1.6.2</div><div id="tag20696" onclick="CopyToClipboard('tag20696');return false;" class="tag-decoration">release-v1</div><div id="tag11162" onclick="CopyToClipboard('tag11162');return false;" class="tag-decoration">release-v1.6</div><div id="tag9732" onclick="CopyToClipboard('tag9732');return false;" class="tag-decoration">release-v1.6.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/3a176063292c14024662468f2f33b4993bc06704" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/46999680023" target="_blank">2026-12-03 00:00:45</a></td></tr>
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
