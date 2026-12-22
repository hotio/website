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
<tr><td><div id="tag4070" onclick="CopyToClipboard('tag4070');return false;" class="tag-decoration">nightly</div><div id="tag1307" onclick="CopyToClipboard('tag1307');return false;" class="tag-decoration">nightly-cba4377</div><div id="tag21292" onclick="CopyToClipboard('tag21292');return false;" class="tag-decoration">nightly-3.3.0.5874</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/cba4377fac54cfdc650b6b21aadc5f1b33fc0f5f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50941312232" target="_blank">2026-12-22 01:05:37</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12663" onclick="CopyToClipboard('tag12663');return false;" class="tag-decoration">release</div><div id="tag31894" onclick="CopyToClipboard('tag31894');return false;" class="tag-decoration">release-6435790</div><div id="tag21088" onclick="CopyToClipboard('tag21088');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/64357903e49e21f059fdf54cd0e1c95d205147ec" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50941365034" target="_blank">2026-12-22 01:05:56</a></td></tr>
<tr><td><div id="tag8806" onclick="CopyToClipboard('tag8806');return false;" class="tag-decoration">testing</div><div id="tag20684" onclick="CopyToClipboard('tag20684');return false;" class="tag-decoration">testing-f2b84cf</div><div id="tag16018" onclick="CopyToClipboard('tag16018');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/f2b84cfb48e4517054b4cc21df601ff876d482e6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50941302808" target="_blank">2026-12-22 01:05:34</a></td></tr>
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
