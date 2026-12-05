---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19692" onclick="CopyToClipboard('tag19692');return false;" class="tag-decoration">v2</div><div id="tag24311" onclick="CopyToClipboard('tag24311');return false;" class="tag-decoration">v2-4e473c7</div><div id="tag24476" onclick="CopyToClipboard('tag24476');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag5362" onclick="CopyToClipboard('tag5362');return false;" class="tag-decoration">v2-v2</div><div id="tag28715" onclick="CopyToClipboard('tag28715');return false;" class="tag-decoration">v2-v2.3</div><div id="tag8010" onclick="CopyToClipboard('tag8010');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/4e473c717e9efdb71bcfc196c4d55b973a19f04d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045260637" target="_blank">2026-12-03 05:48:18</a></td></tr>
<tr><td><div id="tag23226" onclick="CopyToClipboard('tag23226');return false;" class="tag-decoration">v2-develop</div><div id="tag14163" onclick="CopyToClipboard('tag14163');return false;" class="tag-decoration">v2-develop-93211c2</div><div id="tag7344" onclick="CopyToClipboard('tag7344');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag22586" onclick="CopyToClipboard('tag22586');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag26732" onclick="CopyToClipboard('tag26732');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag954" onclick="CopyToClipboard('tag954');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/93211c2c19c3653c9ed74cd7afa41ce6bd9626b8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47281773356" target="_blank">2026-12-04 06:29:54</a></td></tr>
<tr><td><div id="tag30911" onclick="CopyToClipboard('tag30911');return false;" class="tag-decoration">v3</div><div id="tag17919" onclick="CopyToClipboard('tag17919');return false;" class="tag-decoration">v3-3c6cfd8</div><div id="tag22925" onclick="CopyToClipboard('tag22925');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag32129" onclick="CopyToClipboard('tag32129');return false;" class="tag-decoration">v3-v3</div><div id="tag4404" onclick="CopyToClipboard('tag4404');return false;" class="tag-decoration">v3-v3.6</div><div id="tag19421" onclick="CopyToClipboard('tag19421');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/3c6cfd82238c1b9315fbd2fcb6223892c482d2c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045245685" target="_blank">2026-12-03 05:48:10</a></td></tr>
<tr><td><div id="tag8034" onclick="CopyToClipboard('tag8034');return false;" class="tag-decoration">v3-develop</div><div id="tag8555" onclick="CopyToClipboard('tag8555');return false;" class="tag-decoration">v3-develop-7f8c414</div><div id="tag4240" onclick="CopyToClipboard('tag4240');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag17733" onclick="CopyToClipboard('tag17733');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag30381" onclick="CopyToClipboard('tag30381');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag20316" onclick="CopyToClipboard('tag20316');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/7f8c4140fa3d8b2d7bc5ba5d9b5e40e1b81a9413" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553395" target="_blank">2026-12-05 20:59:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
