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
<tr><td><div id="tag22944" onclick="CopyToClipboard('tag22944');return false;" class="tag-decoration">nightly</div><div id="tag23237" onclick="CopyToClipboard('tag23237');return false;" class="tag-decoration">nightly-80c5ef6</div><div id="tag2948" onclick="CopyToClipboard('tag2948');return false;" class="tag-decoration">nightly-3.2.1.5860</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/80c5ef6879233cb993ff551aa22eaaff19285a12" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49909692481" target="_blank">2026-12-16 21:30:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25172" onclick="CopyToClipboard('tag25172');return false;" class="tag-decoration">release</div><div id="tag2751" onclick="CopyToClipboard('tag2751');return false;" class="tag-decoration">release-59fd4d4</div><div id="tag14564" onclick="CopyToClipboard('tag14564');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/59fd4d491fde4fca515d75a0149fbf783c9c3580" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49474480610" target="_blank">2026-12-15 05:52:08</a></td></tr>
<tr><td><div id="tag14620" onclick="CopyToClipboard('tag14620');return false;" class="tag-decoration">testing</div><div id="tag21529" onclick="CopyToClipboard('tag21529');return false;" class="tag-decoration">testing-53abe78</div><div id="tag32042" onclick="CopyToClipboard('tag32042');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/53abe780397746d7c4c662dc2bb72c1c1b4aa31e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49909695525" target="_blank">2026-12-16 21:30:29</a></td></tr>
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
