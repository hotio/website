---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12859" onclick="CopyToClipboard('tag12859');return false;" class="tag-decoration">release</div><div id="tag17141" onclick="CopyToClipboard('tag17141');return false;" class="tag-decoration">release-5d41788</div><div id="tag1492" onclick="CopyToClipboard('tag1492');return false;" class="tag-decoration">release-0.25.136</div><div id="tag16730" onclick="CopyToClipboard('tag16730');return false;" class="tag-decoration">release-v0</div><div id="tag28" onclick="CopyToClipboard('tag28');return false;" class="tag-decoration">release-v0.25</div><div id="tag4864" onclick="CopyToClipboard('tag4864');return false;" class="tag-decoration">release-v0.25.136</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/5d4178882bccda879781f952f590c05f90139327" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48927593075" target="_blank">2026-12-12 03:52:49</a></td></tr>
<tr><td><div id="tag24128" onclick="CopyToClipboard('tag24128');return false;" class="tag-decoration">testing</div><div id="tag24239" onclick="CopyToClipboard('tag24239');return false;" class="tag-decoration">testing-2845f28</div><div id="tag2256" onclick="CopyToClipboard('tag2256');return false;" class="tag-decoration">testing-0.25.136</div><div id="tag9735" onclick="CopyToClipboard('tag9735');return false;" class="tag-decoration">testing-v0</div><div id="tag22260" onclick="CopyToClipboard('tag22260');return false;" class="tag-decoration">testing-v0.25</div><div id="tag21095" onclick="CopyToClipboard('tag21095');return false;" class="tag-decoration">testing-v0.25.136</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/2845f28491276edee587e6070b3f160b0e332c27" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48927572937" target="_blank">2026-12-12 03:52:37</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
