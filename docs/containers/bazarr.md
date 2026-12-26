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
<tr><td><div id="tag24775" onclick="CopyToClipboard('tag24775');return false;" class="tag-decoration">nightly</div><div id="tag17575" onclick="CopyToClipboard('tag17575');return false;" class="tag-decoration">nightly-031b90a</div><div id="tag4075" onclick="CopyToClipboard('tag4075');return false;" class="tag-decoration">nightly-1.6.4-beta.11</div><div id="tag11542" onclick="CopyToClipboard('tag11542');return false;" class="tag-decoration">nightly-v1</div><div id="tag4448" onclick="CopyToClipboard('tag4448');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag27007" onclick="CopyToClipboard('tag27007');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/031b90a0f529d3fa31357bca2b56dbfa7e5bfa96" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51900088907" target="_blank">2026-12-26 05:00:34</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2345" onclick="CopyToClipboard('tag2345');return false;" class="tag-decoration">release</div><div id="tag8081" onclick="CopyToClipboard('tag8081');return false;" class="tag-decoration">release-d1ebe0f</div><div id="tag17256" onclick="CopyToClipboard('tag17256');return false;" class="tag-decoration">release-1.6.3</div><div id="tag7215" onclick="CopyToClipboard('tag7215');return false;" class="tag-decoration">release-v1</div><div id="tag20363" onclick="CopyToClipboard('tag20363');return false;" class="tag-decoration">release-v1.6</div><div id="tag2106" onclick="CopyToClipboard('tag2106');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/d1ebe0f3b3f654ab874db108511127f245d75e25" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51900090878" target="_blank">2026-12-26 05:00:35</a></td></tr>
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
