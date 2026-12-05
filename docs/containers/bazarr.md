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
<tr><td><div id="tag30482" onclick="CopyToClipboard('tag30482');return false;" class="tag-decoration">nightly</div><div id="tag18929" onclick="CopyToClipboard('tag18929');return false;" class="tag-decoration">nightly-1e2f51d</div><div id="tag15311" onclick="CopyToClipboard('tag15311');return false;" class="tag-decoration">nightly-1.6.3-beta.49</div><div id="tag21562" onclick="CopyToClipboard('tag21562');return false;" class="tag-decoration">nightly-v1</div><div id="tag12320" onclick="CopyToClipboard('tag12320');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag23526" onclick="CopyToClipboard('tag23526');return false;" class="tag-decoration">nightly-v1.6.3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/1e2f51dbf213c251c8dfb60c803856c3ac427226" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/47573066240" target="_blank">2026-12-05 21:46:21</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24549" onclick="CopyToClipboard('tag24549');return false;" class="tag-decoration">release</div><div id="tag19248" onclick="CopyToClipboard('tag19248');return false;" class="tag-decoration">release-21d6f10</div><div id="tag18796" onclick="CopyToClipboard('tag18796');return false;" class="tag-decoration">release-1.6.2</div><div id="tag20668" onclick="CopyToClipboard('tag20668');return false;" class="tag-decoration">release-v1</div><div id="tag15871" onclick="CopyToClipboard('tag15871');return false;" class="tag-decoration">release-v1.6</div><div id="tag21592" onclick="CopyToClipboard('tag21592');return false;" class="tag-decoration">release-v1.6.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/21d6f102968c2964924cb07b23226658dc95dd36" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/47573060542" target="_blank">2026-12-05 21:46:16</a></td></tr>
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
