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
<tr><td><div id="tag26649" onclick="CopyToClipboard('tag26649');return false;" class="tag-decoration">nightly</div><div id="tag29376" onclick="CopyToClipboard('tag29376');return false;" class="tag-decoration">nightly-4b387b3</div><div id="tag32538" onclick="CopyToClipboard('tag32538');return false;" class="tag-decoration">nightly-3.1.0.5829</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/4b387b353a13908d4a768d6f19480bcf65d1aeb1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47066556969" target="_blank">2026-12-03 08:26:33</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8640" onclick="CopyToClipboard('tag8640');return false;" class="tag-decoration">release</div><div id="tag32681" onclick="CopyToClipboard('tag32681');return false;" class="tag-decoration">release-0be672a</div><div id="tag8879" onclick="CopyToClipboard('tag8879');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/0be672ac49cffb2219f98f7dd9edf5220571956c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47066550667" target="_blank">2026-12-03 08:26:31</a></td></tr>
<tr><td><div id="tag25489" onclick="CopyToClipboard('tag25489');return false;" class="tag-decoration">testing</div><div id="tag15726" onclick="CopyToClipboard('tag15726');return false;" class="tag-decoration">testing-9ce232f</div><div id="tag30385" onclick="CopyToClipboard('tag30385');return false;" class="tag-decoration">testing-3.1.0.5799</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/9ce232f00baadb6fd1b85baeaa5f0781e47ce6ba" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47066546469" target="_blank">2026-12-03 08:26:29</a></td></tr>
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
