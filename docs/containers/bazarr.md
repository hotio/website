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
<tr><td><div id="tag17411" onclick="CopyToClipboard('tag17411');return false;" class="tag-decoration">nightly</div><div id="tag8033" onclick="CopyToClipboard('tag8033');return false;" class="tag-decoration">nightly-4477140</div><div id="tag27835" onclick="CopyToClipboard('tag27835');return false;" class="tag-decoration">nightly-1.6.4-beta.4</div><div id="tag17772" onclick="CopyToClipboard('tag17772');return false;" class="tag-decoration">nightly-v1</div><div id="tag14226" onclick="CopyToClipboard('tag14226');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag3730" onclick="CopyToClipboard('tag3730');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/4477140492fca7462e6fa11a032a781985889fe2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50281071918" target="_blank">2026-12-18 10:58:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15430" onclick="CopyToClipboard('tag15430');return false;" class="tag-decoration">release</div><div id="tag22092" onclick="CopyToClipboard('tag22092');return false;" class="tag-decoration">release-f11835b</div><div id="tag25711" onclick="CopyToClipboard('tag25711');return false;" class="tag-decoration">release-1.6.3</div><div id="tag26136" onclick="CopyToClipboard('tag26136');return false;" class="tag-decoration">release-v1</div><div id="tag14865" onclick="CopyToClipboard('tag14865');return false;" class="tag-decoration">release-v1.6</div><div id="tag18010" onclick="CopyToClipboard('tag18010');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/f11835bf25ff181237a05019dcb0bb4fc0469cbd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50386940980" target="_blank">2026-12-18 20:57:53</a></td></tr>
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
