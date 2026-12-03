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
<tr><td><div id="tag17860" onclick="CopyToClipboard('tag17860');return false;" class="tag-decoration">nightly</div><div id="tag24332" onclick="CopyToClipboard('tag24332');return false;" class="tag-decoration">nightly-6aa9a71</div><div id="tag28537" onclick="CopyToClipboard('tag28537');return false;" class="tag-decoration">nightly-3.1.0.5829</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/6aa9a716a6dbec5e09007ae1591e4a8a434b6d8a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/46823578321" target="_blank">2026-12-02 06:18:05</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag3932" onclick="CopyToClipboard('tag3932');return false;" class="tag-decoration">release</div><div id="tag31305" onclick="CopyToClipboard('tag31305');return false;" class="tag-decoration">release-db0b077</div><div id="tag27055" onclick="CopyToClipboard('tag27055');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/db0b07782da42b38568f8ddd12419e5a0c60b39d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/46823579531" target="_blank">2026-12-02 06:18:06</a></td></tr>
<tr><td><div id="tag11467" onclick="CopyToClipboard('tag11467');return false;" class="tag-decoration">testing</div><div id="tag5876" onclick="CopyToClipboard('tag5876');return false;" class="tag-decoration">testing-9ce232f</div><div id="tag18839" onclick="CopyToClipboard('tag18839');return false;" class="tag-decoration">testing-3.1.0.5799</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/9ce232f00baadb6fd1b85baeaa5f0781e47ce6ba" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47066546469" target="_blank">2026-12-03 08:26:29</a></td></tr>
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
