---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag24899" onclick="CopyToClipboard('tag24899');return false;" class="tag-decoration">nightly</div><div id="tag21213" onclick="CopyToClipboard('tag21213');return false;" class="tag-decoration">nightly-2f537ab</div><div id="tag12920" onclick="CopyToClipboard('tag12920');return false;" class="tag-decoration">nightly-cd0e38cd4952c61e18a4c5c95e710faf6ca8ff3b</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/2f537abe2be4799c6b38f3305056d6aa58e13367" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/50495802408" target="_blank">2026-12-19 13:56:40</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18816" onclick="CopyToClipboard('tag18816');return false;" class="tag-decoration">release</div><div id="tag14496" onclick="CopyToClipboard('tag14496');return false;" class="tag-decoration">release-c5d00e9</div><div id="tag18299" onclick="CopyToClipboard('tag18299');return false;" class="tag-decoration">release-3.5.2</div><div id="tag6298" onclick="CopyToClipboard('tag6298');return false;" class="tag-decoration">release-v3</div><div id="tag26890" onclick="CopyToClipboard('tag26890');return false;" class="tag-decoration">release-v3.5</div><div id="tag26440" onclick="CopyToClipboard('tag26440');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/c5d00e9d07dcebc336bfda9766cc4a06ec6a20a7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/50350370268" target="_blank">2026-12-18 17:31:54</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
