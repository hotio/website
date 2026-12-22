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
<tr><td><div id="tag16918" onclick="CopyToClipboard('tag16918');return false;" class="tag-decoration">nightly</div><div id="tag29830" onclick="CopyToClipboard('tag29830');return false;" class="tag-decoration">nightly-bc708fa</div><div id="tag14459" onclick="CopyToClipboard('tag14459');return false;" class="tag-decoration">nightly-1.6.4-beta.7</div><div id="tag8773" onclick="CopyToClipboard('tag8773');return false;" class="tag-decoration">nightly-v1</div><div id="tag9110" onclick="CopyToClipboard('tag9110');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag23893" onclick="CopyToClipboard('tag23893');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/bc708fad56b3e262e3a3ec7a75c9aaee59bf2cb5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50959939967" target="_blank">2026-12-22 03:05:45</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29840" onclick="CopyToClipboard('tag29840');return false;" class="tag-decoration">release</div><div id="tag7781" onclick="CopyToClipboard('tag7781');return false;" class="tag-decoration">release-f11835b</div><div id="tag17354" onclick="CopyToClipboard('tag17354');return false;" class="tag-decoration">release-1.6.3</div><div id="tag1133" onclick="CopyToClipboard('tag1133');return false;" class="tag-decoration">release-v1</div><div id="tag7223" onclick="CopyToClipboard('tag7223');return false;" class="tag-decoration">release-v1.6</div><div id="tag15163" onclick="CopyToClipboard('tag15163');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/f11835bf25ff181237a05019dcb0bb4fc0469cbd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50386940980" target="_blank">2026-12-18 20:57:53</a></td></tr>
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
