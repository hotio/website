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
<tr><td><div id="tag22370" onclick="CopyToClipboard('tag22370');return false;" class="tag-decoration">nightly</div><div id="tag23756" onclick="CopyToClipboard('tag23756');return false;" class="tag-decoration">nightly-829b81d</div><div id="tag29331" onclick="CopyToClipboard('tag29331');return false;" class="tag-decoration">nightly-3.1.0.5815</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/829b81d89fac9b909ed6aa114c6ad95ba42c22f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/46288760570" target="_blank">2026-11-29 17:17:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8723" onclick="CopyToClipboard('tag8723');return false;" class="tag-decoration">release</div><div id="tag11749" onclick="CopyToClipboard('tag11749');return false;" class="tag-decoration">release-df8502e</div><div id="tag6189" onclick="CopyToClipboard('tag6189');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/df8502ed9ed1b8693345568f5c999f01edf9bc71" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/46097658623" target="_blank">2026-11-28 02:21:18</a></td></tr>
<tr><td><div id="tag21486" onclick="CopyToClipboard('tag21486');return false;" class="tag-decoration">testing</div><div id="tag17265" onclick="CopyToClipboard('tag17265');return false;" class="tag-decoration">testing-fa58b7f</div><div id="tag11423" onclick="CopyToClipboard('tag11423');return false;" class="tag-decoration">testing-3.1.0.5799</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/fa58b7f32c477d198ad01d5b909934dc4aa56dc0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/46823593321" target="_blank">2026-12-02 06:18:07</a></td></tr>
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
