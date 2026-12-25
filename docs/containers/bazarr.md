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
<tr><td><div id="tag20662" onclick="CopyToClipboard('tag20662');return false;" class="tag-decoration">nightly</div><div id="tag6137" onclick="CopyToClipboard('tag6137');return false;" class="tag-decoration">nightly-82cea59</div><div id="tag5797" onclick="CopyToClipboard('tag5797');return false;" class="tag-decoration">nightly-1.6.4-beta.11</div><div id="tag25966" onclick="CopyToClipboard('tag25966');return false;" class="tag-decoration">nightly-v1</div><div id="tag1679" onclick="CopyToClipboard('tag1679');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag24841" onclick="CopyToClipboard('tag24841');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/82cea592ce10a814b591cc5a4c469970ad0a3488" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51790999864" target="_blank">2026-12-25 13:16:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14163" onclick="CopyToClipboard('tag14163');return false;" class="tag-decoration">release</div><div id="tag13570" onclick="CopyToClipboard('tag13570');return false;" class="tag-decoration">release-68372d9</div><div id="tag2331" onclick="CopyToClipboard('tag2331');return false;" class="tag-decoration">release-1.6.3</div><div id="tag10608" onclick="CopyToClipboard('tag10608');return false;" class="tag-decoration">release-v1</div><div id="tag29270" onclick="CopyToClipboard('tag29270');return false;" class="tag-decoration">release-v1.6</div><div id="tag2173" onclick="CopyToClipboard('tag2173');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/68372d94a45b9a751dce0289326e0598b6ab8f86" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51837656418" target="_blank">2026-12-25 19:37:55</a></td></tr>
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
