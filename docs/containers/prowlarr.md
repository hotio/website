---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag15958" onclick="CopyToClipboard('tag15958');return false;" class="tag-decoration">nightly</div><div id="tag3658" onclick="CopyToClipboard('tag3658');return false;" class="tag-decoration">nightly-14dc5f6</div><div id="tag7771" onclick="CopyToClipboard('tag7771');return false;" class="tag-decoration">nightly-3.3.0.5913</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/14dc5f640aff85540c946a7c179f03b8bdc73e19" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/53135193943" target="_blank">2027-01-01 11:58:21</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15839" onclick="CopyToClipboard('tag15839');return false;" class="tag-decoration">release</div><div id="tag10626" onclick="CopyToClipboard('tag10626');return false;" class="tag-decoration">release-285c9ea</div><div id="tag23473" onclick="CopyToClipboard('tag23473');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/285c9eacdd7a6252ec4e4d119f9de77b4c86a508" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/53135182828" target="_blank">2027-01-01 11:58:13</a></td></tr>
<tr><td><div id="tag8542" onclick="CopyToClipboard('tag8542');return false;" class="tag-decoration">testing</div><div id="tag29908" onclick="CopyToClipboard('tag29908');return false;" class="tag-decoration">testing-19defc0</div><div id="tag23849" onclick="CopyToClipboard('tag23849');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/19defc068c1258b2bf03cbabfb4fa407227e2388" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/53135209164" target="_blank">2027-01-01 11:58:29</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
