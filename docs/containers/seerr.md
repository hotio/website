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
<tr><td><div id="tag22255" onclick="CopyToClipboard('tag22255');return false;" class="tag-decoration">nightly</div><div id="tag27380" onclick="CopyToClipboard('tag27380');return false;" class="tag-decoration">nightly-dd2f1b5</div><div id="tag3885" onclick="CopyToClipboard('tag3885');return false;" class="tag-decoration">nightly-c2b60ff2831e5c887ee3b1c1794d66cc0bafb880</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/dd2f1b5a0b4c498f880c13554b99f76859106425" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/53137806744" target="_blank">2027-01-01 12:22:17</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24199" onclick="CopyToClipboard('tag24199');return false;" class="tag-decoration">release</div><div id="tag4506" onclick="CopyToClipboard('tag4506');return false;" class="tag-decoration">release-20ca22c</div><div id="tag9761" onclick="CopyToClipboard('tag9761');return false;" class="tag-decoration">release-3.5.2</div><div id="tag31494" onclick="CopyToClipboard('tag31494');return false;" class="tag-decoration">release-v3</div><div id="tag5614" onclick="CopyToClipboard('tag5614');return false;" class="tag-decoration">release-v3.5</div><div id="tag30899" onclick="CopyToClipboard('tag30899');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/20ca22ceffdff95fea8f335140a29624e05fb106" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/53137804289" target="_blank">2027-01-01 12:22:15</a></td></tr>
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
